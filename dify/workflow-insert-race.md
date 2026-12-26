# 同一个节点执行，为什么会多出一条历史记录？

Dify 的工作流会分别保存节点开始和结束时的状态。如果两次保存都先查到“记录不存在”，它们就可能用同一个执行 ID 发起插入。

[问题 #48842](https://github.com/langgenius/dify/issues/48842) 的关键在于冲突后的处理。[旧实现](https://github.com/langgenius/dify/blob/8bb345fd10557838ea94edb6e70b7d4a2e287a35/api/core/repositories/sqlalchemy_workflow_node_execution_repository.py#L288-L300)只识别 PostgreSQL 驱动的 `UniqueViolation`。命中后，它会给第二次写入换一个 ID 再插入。这样一次执行就可能在历史里出现两次。

## 让冲突出现在指定位置

[PR #48930](https://github.com/langgenius/dify/pull/48930) 的测试在 SQLAlchemy 发出第一条 `INSERT` 前，先让另一个会话完成保存，再恢复被暂停的写入。这样能稳定重放两种顺序。

| 先写入 | 后到达 | 最终应看到 |
| --- | --- | --- |
| 开始状态 | 成功状态 | 同一行更新为成功，保留输出 |
| 成功状态 | 开始状态 | 同一行仍为成功，输出不丢失 |

[回归测试](https://github.com/langgenius/dify/blob/76cfad65c38c930b81fc608724b25526f5aaec72/api/tests/unit_tests/core/repositories/test_sqlalchemy_workflow_node_execution_repository.py#L1178-L1213)对 `save` 和 `save_with_execution_data` 两个入口分别运行上述两种顺序。除了检查数据库只有一行，还核对执行 ID 未变、输出仍为 `{"result": "done"}`，以及缓存中的状态仍是 `SUCCEEDED`。

修复后，重复插入失败的事务先回滚。[新的保存逻辑](https://github.com/langgenius/dify/blob/76cfad65c38c930b81fc608724b25526f5aaec72/api/core/repositories/sqlalchemy_workflow_node_execution_repository.py#L556-L581)用新会话在同一租户、应用、工作流、运行和触发来源下查找并锁定原 ID 对应的行。这样，迟到的开始状态就不会覆盖已完成的结果。

## 两种不能被吞掉的错误

- 同一个 ID 已被另一次工作流运行占用时，原记录应保持不变，并向调用方报告冲突。
- 缺少必填的 `app_id` 时，应直接报告完整性错误，避免把所有数据库约束错误都当作重复键处理。

在包含 #48930 代码和测试的 Dify 工作树中，装好 API 开发依赖后从仓库根目录运行下面的命令。pytest 会选中 3 个测试函数。第一个循环验证 4 种并发写入情形，另外两个分别验证跨运行的 ID 冲突和缺少必填字段。

```bash
uv run --project api --no-sync pytest -q --no-cov \
  api/tests/unit_tests/core/repositories/test_sqlalchemy_workflow_node_execution_repository.py \
  -k 'concurrent_inserts_preserve_one_finished_execution or duplicate_id_in_another_run or missing_app_id_fails_on_first_insert'
```

在 Dify `8bb345fd1055` 上只加入测试改动，用 SQLite 跑这条命令，两个错误处理用例通过，并发用例抛出 `UNIQUE constraint failed: workflow_node_executions.id`。SQLite 的异常类型不同，旧代码在换 ID 之前就退出了。这个实验能复现写入冲突，无法用它观察 PostgreSQL 里的重复行。再应用 #48930 的实现，三个测试全部通过。
