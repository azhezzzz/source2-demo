# 上游更新流程

本文档是 `on_entity_property_changed` 分支同步上游的唯一当前操作规范。
当前比较基线见 `UPSTREAM_BASELINE.md`，当前功能说明见 `ON_ENTITY_PROPERTY_CHANGED.md`，
精简同步历史见 `ON_ENTITY_PROPERTY_CHANGED_HISTORY.md`。如有冲突，以本文档为准。

## 给新会话的执行入口

新会话收到“更新上游”“更新合并上游”“同步 master”或含义相同的请求时，必须先完整
阅读本文档，再执行任何 fetch、merge、checkout、commit 或 push。无需依赖既往对话，按
本文档即可完成一次更新。

默认把请求理解为：分析并将 GitHub fork 的 `origin/master` 合入
`on_entity_property_changed`。不要把它理解为直接从官方仓库拉取并合并，也不要默认执行
commit、push 或主仓库 gitlink 提交。

如果用户只要求“对比”或“分析”，流程在第 4 步报告分析结果后结束，不执行 merge。
如果用户要求“更新合并”，仍必须先报告分析结果，并在得到明确确认后才能 merge。

## 两阶段执行与提交

1. **同步合并阶段**：拉取最新 `origin/master`，分析并获得合并确认后，仅解决必要冲突和兼容问题，保留已有功能，完成验证；用户授权提交时创建一次合并提交。
2. **检查收缩阶段**：以上一阶段提交为检查起点，逐项比较上游实现和下游调用，检查最小侵入、上游复用及删除条件。优化、测试修正和文档更新独立验证，用户授权提交时再创建一次独立提交。

不要把可独立完成的重构提前混入第一阶段，也不要为制造第二次提交而修改代码。
用户已明确授权两个阶段提交时无需重复询问；只授权合并提交时，后续检查可以继续，第二次提交仍需明确授权。
两个阶段的提交都不代表已授权 push、发布 tag 或提交主仓库 gitlink。
merge commit 创建后，在后续文档变更中回填其准确 hash；后续优化 commit 不能替代上游比较基线。

## 每项本地增量的说明要求

所有相对上游新增或修改的能力，包括公开 API、宏、内部 helper、测试和脚本，必须在
`ON_ENTITY_PROPERTY_CHANGED.md` 记录：

- 作用与行为边界
- 当前调用方或保留依据
- 已检查的上游替代能力与暂不替换的原因
- 可删除的具体条件，以及应一起删除的配套代码
- 验证依据与尚未验证的部分

“新增文件”不等于“应永久保留”，“上游有相似 API”也不等于“可以不经适配直接替换”。
每次同步和新增能力时都要重新核对，不能仅复制上一次的保留结论。

## 强制约束

- 操作前先确认当前目录、分支、工作区状态和 remote
- 保留用户已有的未提交修改；工作区不干净且与合并范围重叠时停止并说明
- 用户未确认前不得 merge 或 rebase
- 默认使用 merge，不把定制分支 rebase 到上游
- 不直接合并官方 `Rupas1k/source2-demo:master`，只合并同步后的 `origin/master`
- 优先复用上游实现，只保留上游尚未覆盖且主项目仍真实依赖的最小补丁
- 不修改 `references/parser_rust_ro` 以外的无关文件
- 不手动编辑生成物，不把 `.dem`、`target/`、临时输出或机器路径加入提交
- commit、push 和主仓库 gitlink 提交都需要用户分别明确授权
- native、Node / wasm 和 benchmark 验证必须串行执行，不得并行

## 仓库与分支关系

- 官方上游：`Rupas1k/source2-demo:master`
- GitHub fork：`azhezzzz/source2-demo`
- fork 上的同步分支：`master`
- 本项目使用的定制分支：`on_entity_property_changed`
- 本地依赖仓库：`references/parser_rust_ro`

用户先在 GitHub 上把 fork 的 `master` 与官方上游同步。本地不直接把官方仓库的
`master` 合入定制分支，而是以同步后的 `origin/master` 为唯一待合并基线。

## 标准流程

### 0. 执行前检查

从主仓库根目录确认：

```bash
git status --short
git ls-files --stage references/parser_rust_ro
git -C references/parser_rust_ro status --short --branch
git -C references/parser_rust_ro remote -v
git -C references/parser_rust_ro branch --show-current
```

必须确认：

- `references/parser_rust_ro` 在主仓库中是 mode `160000` 的 gitlink
- 内部当前分支是 `on_entity_property_changed`
- `origin` 指向 `azhezzzz/source2-demo`
- 内部工作区没有未知或未处理的修改
- 主仓库的无关修改和未跟踪文件不会被本次操作带入

任一条件不满足时，不要自行清理、reset 或覆盖；先报告现状。

### 1. 用户先同步 GitHub fork

由用户在 GitHub 上完成：

```text
Rupas1k/source2-demo:master -> azhezzzz/source2-demo:master
```

用户确认同步完成后，才开始本地流程。

### 2. 刷新远端引用

在 `references/parser_rust_ro` 中执行：

```bash
git fetch origin
```

fetch 只用于刷新引用，不应立即 merge 或 rebase。

### 3. 分析上游变化

从 `UPSTREAM_BASELINE.md` 取得上次已合并的 `origin/master` commit，并比较：

```bash
git log --oneline <baseline>..origin/master
git diff --stat <baseline>..origin/master
git diff --name-status <baseline>..origin/master
```

同时确认分叉状态和预演冲突：

```bash
git rev-list --left-right --count HEAD...origin/master
git merge-base HEAD origin/master
git merge-tree <merge-base> HEAD origin/master
```

分析结果至少应包含：

- 上次基线 commit 与当前 `origin/master` commit
- 新增提交及主要功能变化
- 是否触碰当前分支热点文件
- 是否已有上游能力可以替代或收缩本地实现
- 预计冲突、行为变化和验证风险
- 是否建议合并及理由

热点能力包括（旧私有接口已迁移到上游；清单用于检查，不要求恢复旧实现）：

- `entity-field-updates` / `#[on_field_update]` / `EntityFieldUpdate`
- 捕获前 `filter_entity_field_updates` predicate、默认放行、Rc 转发及多观察者兼容
- 字段捕获相对 Created/Updated 生命周期通知的顺序
- `Entity::fields()` 与 `Entity::get_property(name)` 的公共语义
- 下游数值路径缓存、过滤、最终值读取和 GameTime 同步
- 旧私有宏、flag、FieldPath 公开和 reader helper 的残留；发现后先核对，不自动恢复

如果上游修改了 `Interests`，必须人工检查所有 flag 是否使用唯一 bit，尤其要确认
当前上游 flag 是否唯一。如未来确需私有 flag，还要确认它不与上游重复；发生冲突时只移动私有 flag，不修改上游已有 flag。当前迁移已移除 `TRACK_ENTITY_PROPERTY`。

还必须检查上游是否触碰这些高风险文件：

- `source2-demo/src/parser/demo/svc.rs`
- `source2-demo/src/parser/observer.rs`
- `source2-demo/src/stream/reader/field.rs`
- `source2-demo-macros/src/observer_impl.rs`
- `source2-demo-macros/src/type_utils.rs`
- `source2-demo/src/entity/field/path.rs`
- `source2-demo/src/entity/mod.rs`
- `source2-demo/src/entity/class.rs`

对每个重叠点都要判断：上游是否已经提供等价能力；如果提供，应优先删除或收缩本地
实现，而不是机械保留双方代码。

### 4. 等待用户确认

分析完成后先报告结果。在用户明确确认前，不执行：

```bash
git merge origin/master
```

### 5. 合并并解决冲突

用户确认后执行：

```bash
git merge origin/master
```

冲突处理遵循以下顺序：

1. 优先采用上游现有实现
2. 上游已有等价能力时删除本地重复实现
3. 上游只有相似能力时让本地实现靠拢上游接口
4. 仅保留主项目仍真实依赖、且上游尚未覆盖的最小增量
5. 不直接修改上游已有 flag、协议或公共语义来迁就本分支

解决后必须检查：

```bash
git status --short
git diff --check
rg -n '^(<<<<<<<|=======|>>>>>>>)' .
```

并确认以下行为没有丢失：

- 创建输出完整实体事件，不额外输出业务增量；上游字段回调包含创建是正常行为
- 更新按当前 entity 操作显式写入的路径顺序处理，保留重复/同值写入
- 删除不产生属性增量，暂存数据不跨 entity 生命周期泄漏
- 下游在 Updated 生命周期完成 GameTime 同步后读取最终状态
- 使用上游 `ENTITY_FIELD_UPDATES`，不恢复旧私有 flag
- Created/Updated/Deleted、字段回调、时间同步和最终值语义遵循 [`ENTITY_FIELD_LIFECYCLE.md`](ENTITY_FIELD_LIFECYCLE.md)
- 完整内容、时序与性能验收遵循 `UPSTREAM_MIGRATION_STANDARD.md`

### 6. 验证

本节用于同步上游和影响解析行为的迁移验证。日常只改捕获前过滤补丁时，采用
[`ON_ENTITY_PROPERTY_CHANGED.md`](ON_ENTITY_PROPERTY_CHANGED.md) 的“测试维护范围”执行定向测试；
fork 专属测试只维护该补丁边界，不复制上游测试。本节的完整回归不要求每次小改都重跑。
feature/宏兼容性、捕获策略和性能结论变化时，按实际影响增加检查；只改文档无需运行解析测试。

同步上游时至少执行：

```bash
cargo fmt --all -- --check
cargo test
```

如果合并涉及 feature gate、游戏专用功能或 `Interests`，按需执行：

```bash
cargo test --all-features
```

然后在主仓库执行：

```bash
cargo check --manifest-path core_rust/Cargo.toml
```

涉及解析行为时，还应使用指定录像做 native 验证。native 与 Node / wasm 验证必须串行执行。

验证失败时不要把失败状态描述为完成，也不要为通过测试而删除本分支必要能力。应先定位
失败来自上游行为变化、冲突处理还是下游 API 不兼容，再报告结果。

### 7. 更新记录

更新 `ON_ENTITY_PROPERTY_CHANGED.md` 的“最新上游同步摘要”和验证状态，记录：

- 日期
- 合并前基线 `origin/master` commit
- 本次目标 `origin/master` commit
- merge commit
- 纳入的上游提交摘要
- 冲突及处理方式
- 本地能力保留或收缩情况
- 验证命令和结果

如优化方向发生变化，同时更新 `OPTIMIZATION_DIRECTIONS.md`。

同时更新 `UPSTREAM_BASELINE.md`，只保留最新一次已合并的 `origin/master` commit、
版本和 merge commit。该文件是下一次差异分析的唯一基线来源，不追加历史记录。

### 8. 提交、推送与主仓库 gitlink

`references/parser_rust_ro` 是独立 Git 仓库。只有用户明确要求提交时，才在该目录内
提交；只有用户明确要求推送时，才推送 `on_entity_property_changed`。

依赖仓库提交后，主仓库会显示：

```text
M references/parser_rust_ro
```

这是 gitlink 更新。只有用户明确要求提交主仓库时，才在主仓库提交该 gitlink。
不要把 `.dem`、临时输出或其他无关文件带入提交。

提交前再次检查实际范围：

```bash
git -C references/parser_rust_ro status --short
git -C references/parser_rust_ro diff --check
git status --short
```

提交依赖仓库、推送依赖分支和提交主仓库 gitlink 是三个独立动作，不能因为用户授权其中
一个就推定另外两个也已获授权。

### 9. 合并后的差异检查

第一阶段完成后，按下列命令清点第二阶段检查范围：

```bash
git diff --name-status origin/master...HEAD
git diff origin/master...HEAD -- source2-demo source2-demo-macros
rg -n 'on_field_update|EntityFieldUpdate|capture_field_updates|take_updated_entity_fields|get_property' ../../core_rust/src
rg -n 'on_entity_properties_changed|TRACK_ENTITY_PROPERTY|get_property_by_field_path|field_name_for_path|field_type_for_path' source2-demo source2-demo-macros ../../core_rust/src
```

有未提交修改时，还必须检查 `git diff` / `git diff --cached`，因为三点比较不包含工作区内容。
对照当前功能文档逐项记录保留、复用、收缩或删除结论；不要仅以“无冲突”或“测试通过”代替依赖检查。
检查 flag 时必须遍历声明列表或直接核对源码；`Interests::all().iter_names()` 会跳过完全重叠的别名，不能独立证明 bit 唯一。
新增运行时代码按第 6 步验证；仅改文档时检查链接、接口名称和 Git 基线即可，不重复跑无关构建。

## 完成标准

一次上游更新只有同时满足以下条件才算完成：

- 使用的是用户已在 GitHub 同步后的 `origin/master`
- 合并前已完成差异和风险分析，并得到用户确认
- 冲突已解决且没有遗留 conflict marker
- 下游必要业务能力与时序仍存在；能由上游替代的本地实现已删除或收缩，允许 fork 无运行时差异
- `Interests` 的所有 bit 唯一
- 约定的格式、测试、主仓库编译和必要解析验证已完成或明确标记为待用户验证
- `ON_ENTITY_PROPERTY_CHANGED.md` 已记录本次基线、目标、merge、冲突和验证结果
- `UPSTREAM_BASELINE.md` 已更新为本次合并使用的 `origin/master`
- 每项保留的本地增量已说明作用、上游替代情况和删除条件
- 两阶段改动在获得提交授权时分别提交，未混入无关重构
- 未提交或推送任何未经用户授权的内容

## 当前脚本状态

主仓库的 `scripts/update_parser_rust_ro.sh` 暂不可作为本流程入口，原因包括：

- 依赖当前仓库缺失的 `.gitmodules`
- 固定更新 `on_entity_property_changed`，没有执行基线差异分析
- 会自动 checkout、add 和 commit
- 不符合“先分析、用户确认后合并、明确要求后提交”的当前规则

在脚本按本文档重写前，应使用上述 Git 命令手动执行流程。
