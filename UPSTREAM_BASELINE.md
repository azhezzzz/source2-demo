# 上游比较基线

本文档只保存下一次上游更新分析必须使用的当前基线。每次成功合并新的
`origin/master` 后都必须更新本文件，不在这里堆叠历史记录。

- 最近更新时间：`2026-12-12`
- 当前已合并的 `origin/master`：`f4e6a703588ed5ecafce243386376a5acc98b54c`
- 对应上游版本：`0.6.2`
- merge commit：`b1ea66e782e547dcfad442f3a77f39e3df46dda7`
- 合并后检查：保留原捕获前实体过滤，无新增运行时补丁或重构；验证结果见 `ON_ENTITY_PROPERTY_CHANGED.md`。

上述 merge commit 为固定记录，不表示工作区 HEAD 将永远停在该提交；
读取当前 HEAD 使用 `git rev-parse HEAD`，但上游差异比较仍只使用下面的上游基线。

下一次用户在 GitHub 同步 fork `master` 后，先执行 `git fetch origin`，再比较：

```bash
git log --oneline f4e6a703588ed5ecafce243386376a5acc98b54c..origin/master
git diff --stat f4e6a703588ed5ecafce243386376a5acc98b54c..origin/master
git diff --name-status f4e6a703588ed5ecafce243386376a5acc98b54c..origin/master
```

不要使用当前 `on_entity_property_changed` 的 HEAD 代替上面的 `origin/master` 基线。
