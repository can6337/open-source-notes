# 文档状态是 FAILED，Python SDK 为什么读不到错误详情？

先把 HTTP 响应和 SDK 对象分开检查。在 [RAGFlow #23905](https://github.com/infiniflow/ragflow/pull/23905) 的例子里，接口返回了 `latest_ingestion_event`，但旧版 `Document` 构造时会跳过未预先声明的属性。

## 不连接服务端也能复现

在装有该 PR 版本 SDK 的 Python 环境中运行。这里用固定响应模拟列表接口，通过真正的 `DataSet.list_documents()` 构造文档。

```python
from unittest.mock import Mock
from ragflow_sdk import DataSet

client = Mock()
event = {"id": 42, "message": "Parsing failed", "error_code": "parse_error"}
rows = [
    {"id": "a", "dataset_id": "demo", "ingestion_status": "FAILED", "latest_ingestion_event": event},
    {"id": "b", "latest_ingestion_event": None},
    {"id": "c"},
]
client.get.return_value.json.return_value = {"code": 0, "data": {"docs": rows}}

a, b, c = DataSet(client, {"id": "demo"}).list_documents()
assert a.latest_ingestion_event.message == "Parsing failed"
assert a.to_json()["latest_ingestion_event"] == event
assert b.latest_ingestion_event is None
assert c.latest_ingestion_event is None
```

## 同一个对象连续更新时会怎样？

| 响应顺序 | 预期行为 |
| --- | --- |
| 读取列表，带事件 42 | 保存事件 42 |
| 第一次更新被服务端拒绝 | 抛出异常，保留上次成功的结果 |
| 第二次更新成功，仍为 `FAILED`，但省略事件 | 清空旧事件，避免误报上一次的错误 |

接着运行下面这段代码。两次更新沿用上面的 `a`，这样才能检查旧事件会不会残留。

```python
client.patch.return_value.json.side_effect = [
    {"code": 102, "message": "document cannot be modified"},
    {"code": 0, "data": {"ingestion_status": "FAILED"}},
]
try:
    a.update({"name": "rejected.txt"})
except Exception as exc:
    assert str(exc) == "document cannot be modified"
else:
    raise AssertionError("expected the server to reject the update")
assert a.latest_ingestion_event.id == 42

a.update({"name": "accepted.txt"})
assert a.ingestion_status == "FAILED"
assert a.latest_ingestion_event is None
```

`None` 只说明本次响应没有可用的事件详情。服务端在没有事件或查询事件失败时都可能省略这个字段，判断解析状态仍要看 `ingestion_status`。

这项修复于 2026 年 12 月 23 日[合入 RAGFlow 主分支](https://github.com/infiniflow/ragflow/commit/46f5d8d477824ca9012f9ace5c1142dbbb81db8c)。[查看列表与更新的回归测试](https://github.com/infiniflow/ragflow/pull/23905/files)
