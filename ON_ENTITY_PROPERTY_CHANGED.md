# 字段更新能力：当前上游复用状态

当前迁移采用上游 `0.6.0 / 28241689` 的字段更新能力。本分支名称仍为
`on_entity_property_changed`，但已删除旧私有通知链，只在上游字段更新能力上增加捕获前实体过滤。旧私有接口不再是保留要求。
验收标准和结果见 [`UPSTREAM_MIGRATION_STANDARD.md`](UPSTREAM_MIGRATION_STANDARD.md)。

- 实体字段生命周期与输出时序：[`ENTITY_FIELD_LIFECYCLE.md`](ENTITY_FIELD_LIFECYCLE.md)
- 更新流程：[`UPSTREAM_UPDATE_WORKFLOW.md`](UPSTREAM_UPDATE_WORKFLOW.md)
- 上游比较基线：[`UPSTREAM_BASELINE.md`](UPSTREAM_BASELINE.md)
- 历史记录：[`ON_ENTITY_PROPERTY_CHANGED_HISTORY.md`](ON_ENTITY_PROPERTY_CHANGED_HISTORY.md)
- 后续收缩：[`OPTIMIZATION_DIRECTIONS.md`](OPTIMIZATION_DIRECTIONS.md)

## 最新上游同步摘要（2026-12-12）

- 合并前上游基线：`28241689e75fdee539009dac211e5b7feab24b70`（0.6.0）。
- 本次目标：`f4e6a703588ed5ecafce243386376a5acc98b54c`（0.6.2）。
- 在 `on_entity_property_changed` 无冲突合并 `origin/master`；merge commit 为 `b1ea66e782e547dcfad442f3a77f39e3df46dda7`。本次检查与记录独立提交，未推送。
- 上游新增路径缓冲扩容、缓冲堆分配以修复栈溢出、量化浮点编码修复及版本更新。
- 按用户要求保持上游代码原样；`cargo fmt --all -- --check` 和合并 diff 的空白检查会报告上游 `decoder.rs` 的双空格及行尾空白，未自行修正。
- 合并后复核：相对目标上游仍只有原捕获前过滤与专属测试（5 文件，新增 161 行、删除 2 行），上游尚无等价替代；作用、调用方和删除条件仍见下文。本次不新增运行时补丁或重构。
- 逐项检查 22 个 `Interests` flag，bit 唯一；未恢复旧私有接口。下游仍调用捕获前过滤、暂存更新并在 Updated 生命周期读取最终状态。
- 默认 `cargo test`：40 单测、61 doctest 通过；全部 feature：48 单测、65 doctest 通过，两组均忽略 15 doctest。过滤补丁两项专属测试实际运行并通过。
- 宿主 `npm run verify:bridge` 通过：Rust check、lib/binary 各 32 项测试、bundler WASM 构建、Node 类型检查。宿主 Cargo.lock 仅更新 3 个本地包至 0.6.2。
- 原生 release 解析用户提供的 `8772835058.dem` 通过：1,077,276 事件，163,633,921 batch 字节。录像 SHA-256：`8528287c8e0f3f5e4af21f1ac787f0289e06efd3f036e03017b8ec9558ea58f8`。
- 使用宿主 `tests/replay-compare/` 串行对比线上 Rust `latest`（镜像摘要 `sha256:b32a0036f73ac0038fd5c0b4618fe3a8b55c039b7da895bc72eb37b1d2f160b0`，应用 8.1.0）与当前代码：`8772835058`、`8810452708`、`8817110736` 三场均通过，全部业务 JSON 差异为 0。宿主本地报告位于忽略目录 `replay-compare/output/report.md`。
- 本轮未比较 native batch 字节内容及完整 Node 原始/派生事件流；未验证数据库、浏览器 UI、发布消费者。业务 JSON 一致不能代替这些验收；单次计时不作为稳定性能结论。
- `UPSTREAM_BASELINE.md` 已切换至本次目标并回填准确 merge hash。

## 上游直接提供的能力

下游 `core_rust/Cargo.toml` 启用 `entity-field-updates`，使用：

```rust
#[on_field_update]
fn capture_entity_field_updates(
    &mut self,
    entity: &Entity,
    updates: &[EntityFieldUpdate],
) -> ObserverResult
```

每条更新来自上游 `source2_demo::metadata::EntityFieldUpdate`：

| 字段 | 作用 |
| --- | --- |
| `path: Vec<u16>` | 数值路径，用于 class 内字段缓存和斜杠路径字典身份 |
| `name: String` | serializer 字段名，用于现有字段过滤及 Node `changedFields` 恢复 |
| `field_type: String` | schema 类型，保持与原字段元数据一致 |
| `before` / `after` | 写入前/单次写入后的值；本迁移不将 `after` 无条件视为最终状态 |

路径解析、字段解码、写入捕获、observer 宏、interest flag、全量 `Entity::fields()` 和
`Entity::get_property(name)` 均使用上游实现。无需修改 protobuf、协议、prelude 或解码循环。

## 已删除的本地 parser 增量

以下项目在本次迁移中整组移除，不能按旧文档机械恢复：

- `TRACK_ENTITY_PROPERTY` 私有 flag
- `#[on_entity_properties_changed]` 入口、参数识别、宏生成分支
- 自建 Observer 路径回调和 `Rc<RefCell<_>>` 转发
- `FieldPath` 的公开可见性及 re-export
- `Entity::get_property_by_field_path` wrapper
- `Class::field_name_for_path`、`Class::field_type_for_path`
- reader 的 `paths_count`、`field_paths()` 和 svc 额外分发
- 仅用于上述私有功能的两项 fork 测试；相应业务适配测试移到下游

检查方法：`git diff origin/master -- source2-demo source2-demo-macros` 应只包含下述捕获前过滤及测试，
已提交内容用 `git diff origin/master...HEAD -- source2-demo source2-demo-macros` 检查；
有未提交修改时，还需结合 `git diff` / `git diff --cached` 核对，三点比较不包含工作区。

## 唯一保留的运行时补丁：捕获前实体过滤

上游 `#[wants_entity_field_updates]` 没有 entity 参数；`#[on_field_update]` 的过滤在捕获后执行，
不能避免被排除实体的路径 Vec、名称/类型 String、before 查询与值克隆。
中等录像调查中，22,510,315 次捕获写入的 14,917,264 次（66.3%）来自配置排除的类型；
名称与类型临时字符串累计 986,765,988 字节。这是累计分配量，不是峰值内存。

新增 `Observer::filter_entity_field_updates(&Entity) -> bool` 及同名宏属性，默认 true，
`Rc<RefCell<_>>` 转发。下游调用现有 `runtime_config.should_skip_entity`，不复制过滤规则。
svc 在分配元数据前检查每个有字段 interest、且 wants=true 的观察者；全部拒绝时走上游普通解码。
只要一个观察者需要，就继续使用原有 `read_fields_with` / `EntityFieldUpdate`，通知时再次按观察者过滤。
不关闭实体状态维护，不改变字段解码、批次内容、生命周期顺序或其他观察者的默认行为。
谓词仅依赖 class 等稳定身份，不应依赖本次写入前后会变化的字段状态。

补丁涉及 observer trait/转发、svc 两处判定、宏声明与生成，以及默认放行/选择/共享转发及多观察者、解码状态测试。
不增加 flag、不重新公开 FieldPath、不恢复私有 reader/helper 或元数据实现。
**删除条件**：上游提供等价的捕获前实体级 predicate 后，迁移下游调用并完整回归，
一起删除该 trait 方法/转发、宏、svc 判定和专属测试。不能用捕获后过滤冒充替代。

### 补丁大小与逐文件范围

以提交 `9cc78a9` 相对上游 `28241689` 为统计口径，不含文档和下游适配：
运行时/宏修改 4 个文件，新增 59 行、删除 2 行，净增加 57 行（包含注释和空行）；
专属测试新增 102 行，分别放在 svc 和 tests 中。合计 5 个文件，新增 161 行、删除 2 行。
这个数字描述相对上游的最终差异，不是本轮删除旧实现的改动量；后续修改须重新统计。

| 文件 | 相对上游的改动 | 删除时一起处理 |
| --- | --- | --- |
| `source2-demo/src/parser/observer.rs` | 增加默认 true 的实体 predicate，以及 Rc/RefCell 转发（15 行） | trait 方法、说明与转发 |
| `source2-demo/src/parser/demo/svc.rs` | 捕获前和分发前各调用 predicate（运行时新增 3 行）；另有 70 行解码/多观察者测试 | 两处判定及专属测试模块 |
| `source2-demo-macros/src/lib.rs` | 新增 `#[filter_entity_field_updates]` 标记宏及说明（10 行） | 宏声明与说明 |
| `source2-demo-macros/src/observer_impl.rs` | 属性识别、feature 检查、参数检查与 trait 方法生成（新增 31 行、删除 2 行） | 此属性的分支、参数 helper 和生成逻辑 |
| `source2-demo/src/tests.rs` | 默认放行、按 class 选择和共享转发测试（32 行） | 该补丁专属测试 |

`entity-field-updates` feature、`EntityFieldUpdate`、`#[on_field_update]`、
`#[wants_entity_field_updates]` 均来自上游，不属于本地新增能力，删除本补丁时应保留。
下游 Rust 决定过滤规则；fork 只提供调用时机。下游回调收到更新后再过滤，已经无法省去上游的元数据分配。

### 可以删除的具体情形

1. **上游提供等价能力**：必须能在路径/名称/类型及前后值构造之前，按实体和观察者决定是否捕获；
   拒绝时继续维护实体状态，多个观察者互不屏蔽。迁移下游调用后，删除上表代码及其专属测试。
   上游仅提供捕获后回调过滤不满足条件。
2. **这项性能需求消失**：下游不再使用字段捕获，或经同配置复测、用户明确接受去掉提前过滤的性能成本，
   也可以恢复纯上游。此时删除下游 `include_entity_field_updates` 及其属性，再删除上表补丁。

删除或更换实现涉及捕获路径变化，需要确认输出一致并复测性能；此前约 +52%/+62% 的纯上游结果是
特定版本和样本的历史记录，不能代替未来版本的重新测量。上游已有等价实现且测试覆盖同一边界时，
直接复用其测试，不继续保留重复的 fork 专属测试。

### 测试维护范围

**本 fork 新增测试只覆盖这个补丁**，不复制上游对字段解码、元数据和通知机制的测试，也不删除上游原有测试。
目前只维护两项专属测试：

- `entity_capture_filter_defaults_and_shared_observer_forwarding`：默认放行、实体类型选择、宏生成及共享转发。
- `excluded_capture_still_decodes_and_other_observers_can_capture`：全部拒绝时状态仍更新；另一个观察者接受时仍捕获，并只向接受者通知。

只调整该补丁、未变更上游版本或下游契约时，定向运行以下两项即可作为日常测试入口：

```bash
cargo test -p source2-demo --no-default-features --features dota,entity-field-updates entity_capture_filter_defaults_and_shared_observer_forwarding
cargo test -p source2-demo --no-default-features --features dota,entity-field-updates excluded_capture_still_decodes_and_other_observers_can_capture
```

2026-12-01 已按上述命令串行验证，两项各运行 1 test，均通过。

两条命令串行执行，确认各有 1 项测试实际运行，不能把 feature 未启用导致的 0 tests 当作通过。
若修改 feature gate、宏参数或默认行为，还需相应的编译/兼容检查；改变捕获策略或声称性能收益时，
用同输入做内容与性能对照。同步上游、首次引入/删除补丁、变更下游适配仍按更新流程和迁移标准做完整回归。
只改文档检查 diff 与链接即可，不重复执行录像、wasm 或 benchmark。

## 下游适配的作用与删除条件

下游为本仓库所属的 `dota_dem_parser_rust` 主仓库，业务消费者为其相邻的 `dota_dem_parser_js`。
后者经 `core_node` 接收事件和查询实时状态，不直接依赖私有 Rust API。

| 下游适配 | 为什么需要 | 何时可以删除或收缩 |
| --- | --- | --- |
| 数值路径到 `Rc<CachedFieldMeta>` 的 class 级缓存 | 复用上游名称/schema 类型，缓存字段过滤与斜杠路径字符串，避免每次克隆元数据 | 下游协议不再需要这些映射，或上游可直接提供同等稳定元数据引用且实测成本可接受 |
| 单操作暂存元数据引用与 entity 身份 | 上游先字段回调、后 Created/Updated 通知；必须丢弃创建增量，保留重复路径顺序，并防止跨 entity 生命周期串批次 | 上游提供可在 Updated 生命周期处理后消费的批次，或业务明确接受新的时序且完整回归通过 |
| Updated 回调完成游戏时间同步后按名称读取最终值 | 原始事件使用同步后的 GameTime，重复写入/父子覆盖需以最终实体状态为准，缺失字段仍跳过 | 上游提供同语义最终值与相同时序，或业务契约经明确调整后验证通过；不能仅因存在 `after` 就删除 |
| 元数据 Rc 复用 | 暂存批次只复制轻量引用，避免每次克隆名称、schema 类型及路径文本 | 暂存机制消失，或新的公共元数据引用可直接使用 |
| `#[wants_entity_field_updates]` 控制启动快照 parser | 启动 parser 仅提取末帧快照，不输出业务事件；关闭无用写入捕获，正常正向 parser 继续启用 | 启动快照流程不再安装 analyzer，或上游解析流程已自然避免无用捕获 |
| 生命周期、重复路径、缺失最终值和身份检查测试 | 防止回归到创建输出增量、消费两次、跨对象串批次或错误使用 `after` | 相关适配被删除后由新方案等价测试替代 |

`core_node` 的实体状态、过滤、二进制 v5、字段映射字典和 JS 派生事件属于业务契约，
不因 parser fork 可以收缩而直接删除。JS 业务仓库源码暂不需要改变。

## 本仓库仍保留的自建文件

| 文件 | 作用 | 删除条件 |
| --- | --- | --- |
| 本说明、实体字段生命周期、更新流程、比较基线、同步历史、优化方向、迁移标准 | 记录复用边界、同步与迁移证据，区分当前状态和历史实现 | 完全停止维护 fork/发布链后按追溯需求归档；基线在停止同步前保留 |
| `scripts/release-tag.sh` | 人工发布 fork 分支与 tag 的便利脚本，不参与解析 | 不再发布 fork tag，或统一发布流程覆盖此需求后删除；本次不执行 |

## 验证状态

- 3 个录像 node 配置、短录像 browser 配置：native batch 字节完全一致；Node 原始/派生事件、实体与 string table 状态、离线 JS 业务摘要全部一致。
- 默认/全部 feature 测试、下游 Rust 测试、bundler wasm 构建通过；新增测试覆盖跳过捕获仍解码、多观察者独立分发、默认放行和共享转发。
- 当前交替 Node/JS 对照：短/中录像各 3 次中位数分别约 +7.8%/+11.0%；大录像单次约 +7.6%，不能作为稳定分布结论。
- 接受剩余适度成本，继续使用上游元数据/通知，不保留试验过的统计缓存和缓冲回收。详细计时、输入及限制见迁移标准文档。
- 数据库落库、浏览器 UI 和发布消费者未验证；browser 配置的 Node 回归不代替浏览器实跑。
- 本次迁移按用户授权单独提交；未推送或发布，主仓库 gitlink 和下游适配需另行提交。

历史上 `0.5.9` 的 fixed8 修复和 `9032881092.dem` native 通过记录见 Git 历史，
不表示本次已经重新验证该录像。
