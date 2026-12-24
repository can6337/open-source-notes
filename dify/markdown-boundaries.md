# 分段时怎样保住 Markdown 开头的符号？

在 Dify 知识库里，`**Warning**` 如果变成 `Warning**`，先检查分段结果。即便原文完整，分段后的清理步骤也可能把开头的星号当作杂字符删掉。

## 一个能同时检验保留和过滤的样本

把下面四段放在同一份文档里。使用自定义分段，分隔符为两个换行符 `\n\n`，最大长度设为 256 个 token。

````text
**Warning**: do not delete

```python
print(1)
```

`pip install dify` first

...
````

在 [PR #48928](https://github.com/langgenius/dify/pull/48928) 的回归测试中，分段器输出三段。第一段两侧的双星号完整，第二段保留代码围栏和语言，第三段保留行内代码的反引号。最后一段只含标点，被过滤掉。

## 还要检查没有配对的符号

| 输入 | 清理后的预期文本 | 要防止的错误 |
| --- | --- | --- |
| `**强调**` | `**强调**` | 删除成对的开头标记 |
| `**unmatched` | `unmatched` | 无条件保留游离标记 |
| `$100 per seat` | `$100 per seat` | 丢失货币单位 |
| `.NET is a framework` | `.NET is a framework` | 改写专有名词 |
| `*******` | 空字符串 | 索引无内容的分段 |

单测检查每个字符串的输出，段落测试再检查分段数量和顺序。只断言“返回了三段”会漏掉内容损坏的情况。

[原始问题 #45526](https://github.com/langgenius/dify/issues/45526) · [清理函数和段落回归测试](https://github.com/langgenius/dify/pull/48928/files)
