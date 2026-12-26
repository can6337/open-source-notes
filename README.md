# 开源修复笔记

把公开 PR 中容易漏测的边界条件整理成可以复现的小例子。每篇都附上输入、预期结果和上游链接，方便在评审或升级时复查。

| 项目 | 案例 | 上游 PR |
| --- | --- | --- |
| Dify | [导入 cURL 后，为什么下一页的参数不见了？](dify/curl-query.md) | [#48929](https://github.com/langgenius/dify/pull/48929) |
| RAGFlow | [没改前端，为什么会报前端许可证错误？](ragflow/ci-license-check.md) | [#23905](https://github.com/infiniflow/ragflow/pull/23905)、[#23906](https://github.com/infiniflow/ragflow/pull/23906) |
| Dify | [分段时怎样保住 Markdown 开头的符号？](dify/markdown-boundaries.md) | [#48928](https://github.com/langgenius/dify/pull/48928) |
| RAGFlow | [文档状态是 FAILED，Python SDK 为什么读不到错误详情？](ragflow/sdk-ingestion-event.md) | [#23905](https://github.com/infiniflow/ragflow/pull/23905) |
| Dify | [同一个节点执行，为什么会多出一条历史记录？](dify/workflow-insert-race.md) | [#48930](https://github.com/langgenius/dify/pull/48930) |
