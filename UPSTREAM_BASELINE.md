# 上游比较基线

本文档只保存下一次上游更新分析必须使用的当前基线。每次成功合并新的
`origin/master` 后都必须更新本文件，不在这里堆叠历史记录。

- 最近更新时间：`2026-12-01`
- 当前已合并的 `origin/master`：`28241689e75fdee539009dac211e5b7feab24b70`
- 对应上游版本：`0.6.0`
- merge commit：`716f4020c07e76862f6bff557f83e2dad43cb735`
- 最近已提交的合并后优化：`66a724fd7e77bc86fc848892270e8efd04c62f50`

上述 merge 与优化 commit 为固定记录，不表示工作区 HEAD 将永远停在这些提交；
读取当前 HEAD 使用 `git rev-parse HEAD`，但上游差异比较仍只使用下面的上游基线。

下一次用户在 GitHub 同步 fork `master` 后，先执行 `git fetch origin`，再比较：

```bash
git log --oneline 28241689e75fdee539009dac211e5b7feab24b70..origin/master
git diff --stat 28241689e75fdee539009dac211e5b7feab24b70..origin/master
git diff --name-status 28241689e75fdee539009dac211e5b7feab24b70..origin/master
```

不要使用当前 `on_entity_property_changed` 的 HEAD 代替上面的 `origin/master` 基线。
