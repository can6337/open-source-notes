# 导入 cURL 后，为什么下一页的参数不见了？

在 Dify 工作流的 HTTP 请求节点里，打开 cURL 导入框，粘贴下面这行并保存。查看节点生成的 URL 和查询参数即可，无需发送请求。

```text
curl 'https://example.com/list?cursor=YWJjZA==&next=/items?page=2&limit=10'
```

两版解析器都得到 `https://example.com/list`。差别在参数列表里。

| 参数 | 原版 `c2d00af96c` | PR 版本 `88ee33e36e` |
| --- | --- | --- |
| `cursor` | `"YWJjZA: : "` | `"YWJjZA=="` |
| `next` | `"/items"` | `"/items?page=2"` |
| `limit` | 丢失 | `"10"` |

原版在每个 `?` 处切分 URL，只取第一个和第二个问号之间的内容，随后又把每个 `=` 都替换成了冒号和空格。这样既会丢掉后面的参数，也会改写游标末尾的填充字符。

PR 只用第一个 `?` 定位查询串，按 `&` 拆成参数后，每项只处理第一个 `=`。验证时可以把 `limit` 放在最后，检查解析器有没有截断后续内容。

## 再试一组

```text
curl -X POST 'https://example.com/list?tag=a&tag=b&resume=ZXhhbXBsZQ%3D%3D&empty=&filter=x=y=z'
```

导入后，方法应为 `POST`，两个 `tag` 按原顺序保留，`resume` 仍以 `%3D%3D` 结尾，`empty` 存在且值为空，`filter` 的值为 `x=y=z`。

[问题 #48926](https://github.com/langgenius/dify/issues/48926) · [代码和回归测试 #48929](https://github.com/langgenius/dify/pull/48929/files)
