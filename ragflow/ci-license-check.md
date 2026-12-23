# 没改前端，为什么会报前端许可证错误？

RAGFlow 的 [Python SDK 修复](https://github.com/infiniflow/ragflow/pull/23905) 和 [Gmail 同步修复](https://github.com/infiniflow/ragflow/pull/23906) 都没动 `web/src`。两次预检却都报告 `decision-model-value.ts` 和它的测试文件缺少 Apache-2.0 许可证头。

## 先对照三个提交

对照 [#23905 的日志](https://github.com/infiniflow/ragflow/actions/runs/50713714138/job/156608365579) 和 [#23906 的日志](https://github.com/infiniflow/ragflow/actions/runs/50715357872/job/156608334964)，两次检查的 `BASE_COMMIT` 都是 `99b71423cfb3`。[检查脚本](https://github.com/infiniflow/ragflow/blob/99b71423cfb31fbd251592837c3c4bc8c7ff2cbb/tools/weblicensecheck/main.go#L115-L134) 通过 `git diff --diff-filter=A` 找出比较范围内新增的前端文件。

先从日志的检出步骤找到测试用的合并提交。运行 `git log -1 --format=%P <合并提交>` 可以看到它的两个父提交，分别来自当时的主分支和 PR 分支。

在有相应历史记录的 RAGFlow 本地仓库中，分别检查这三个版本。

```bash
git diff --name-only --diff-filter=A 99b71423cfb3...867309a12 -- web/src
git diff --name-only --diff-filter=A 99b71423cfb3...eaee5fbab -- web/src
git diff --name-only --diff-filter=A 99b71423cfb3...44522917fa74 -- web/src
```

前两行分别检查两个 PR 自己的改动，均无输出。第三行检查当时参与合并测试的主分支，恰好列出上面两个文件。这两份文件来自主分支，也进入了这次检查的比较范围。

## 保持 PR 内容不变，再测一次

下面是本地运行 `go run ./tools/weblicensecheck --base 99b71423cfb3` 的结果。两组都使用同一版检查工具，表中列出的是测试用的合并提交。

| PR | 旧版主分支 `44522917fa74` | 含修复的主分支 `f2aba0512585` |
| --- | --- | --- |
| #23905 | `06cf7633a48e` 报两处错误 | `e252100bee77` 通过 |
| #23906 | `8049fe9dab8f` 报两处错误 | `face76f7fb98` 通过 |

上游在 [#23939](https://github.com/infiniflow/ragflow/pull/23939) 补齐了两个文件的许可证头。在修复前的 `f648b71ae0b5` 和修复后的 `90e964ccda9b` 分别运行同一命令，结果也从失败变成通过。

这是一次历史预检的本地复现。之后上游已将许可证检查拆成[单独的工作流](https://github.com/infiniflow/ragflow/pull/23994)。排查新的失败时，先从日志中确认实际检出的提交和比较起点。
