# `on_entity_properties_changed` 当前分支说明

本文档只描述 `on_entity_property_changed` 分支当前仍有效的功能和相对上游保留的最小差异。

- 上游更新流程：[`UPSTREAM_UPDATE_WORKFLOW.md`](UPSTREAM_UPDATE_WORKFLOW.md)
- 当前比较基线：[`UPSTREAM_BASELINE.md`](UPSTREAM_BASELINE.md)
- 精简同步历史：[`ON_ENTITY_PROPERTY_CHANGED_HISTORY.md`](ON_ENTITY_PROPERTY_CHANGED_HISTORY.md)
- 后续收缩方向：[`OPTIMIZATION_DIRECTIONS.md`](OPTIMIZATION_DIRECTIONS.md)

旧版单字段回调、regex 过滤、旧 compare 口径和旧同步步骤均不再有效。

## 当前目标

在尽量复用上游实现的前提下，为 `source2-demo` 补充 entity 更新时的批量属性变化通知，
供下游只处理当前 entity 更新操作中由网络显式写入的字段。

当前回调为：

```rust
fn on_entity_properties_changed(
    &mut self,
    ctx: &Context,
    entity: &Entity,
    field_paths: &[FieldPath],
) -> ObserverResult
```

## 当前行为语义

- entity 创建时不触发属性变化回调
- 每次 entity 更新操作回调一次，返回该操作显式写入的全部 `FieldPath`（不是整个 packet 中所有 entity 的集合）
- entity 删除时不触发属性变化回调
- 回调读取到的是更新后的 entity 状态
- 这里的“变化”指网络写入，不比较新旧值是否相等；同值写入也保留，保持解码顺序
- 没有关注者时不分配路径集合；有关注者时借用 reader 缓冲区，调用方若需跨回调保存应自行复制
- 不支持旧版单字段 `on_entity_property_changed`
- 不支持 `class_pattern`、`property_pattern` 或 regex 过滤

## 当前必须保留的最小能力

1. `Interests::TRACK_ENTITY_PROPERTY`
2. `#[on_entity_properties_changed]`
3. `FieldPath` 的对外可见性
4. `Entity::get_property_by_field_path(&FieldPath)`
5. `Class::field_name_for_path(&FieldPath) -> String`
6. `Class::field_type_for_path(&FieldPath) -> String`
7. 内部 `FieldReader::field_paths()`

这些能力目前仍被主项目用于 entity 增量输出。删除取决于下游迁移和验证结果；即使上游已有相似能力，也不能直接移除仍在调用的接口。

## `Interests` bit

本分支私有 flag 当前使用：

```rust
TRACK_ENTITY_PROPERTY = 1 << 22
```

上游 `0.6.0` 使用 `RAW_PACKET_MESSAGE = 1 << 19`、
`ENTITY_FIELD_UPDATES = 1 << 20` 和 `FULL_PACKET_SNAPSHOTS = 1 << 21`。
本分支已移动私有 flag，保留所有上游 flag 的值。后续同步必须检查 bit 唯一性。

## 相对上游保留的源码差异

当前功能涉及以下文件：

- `source2-demo-macros/src/lib.rs`
- `source2-demo-macros/src/observer_impl.rs`
- `source2-demo-macros/src/type_utils.rs`
- `source2-demo/src/entity/class.rs`
- `source2-demo/src/entity/field/mod.rs`
- `source2-demo/src/entity/field/path.rs`
- `source2-demo/src/entity/mod.rs`
- `source2-demo/src/parser/demo/svc.rs`
- `source2-demo/src/parser/observer.rs`
- `source2-demo/src/stream/reader/field.rs`
- `source2-demo/src/tests.rs`（本地回归检查）

每次同步上游后应重新通过 `git diff origin/master...HEAD` 核对这份清单，不应机械沿用。

## 本地增量的作用与删除条件

本表覆盖 `0.6.0 / 28241689` 上保留的全部源码增量及新增辅助文件。下游路径均相对主仓库根目录。

| 本地增量 | 作用与当前依赖 | 上游复用情况 | 可删除条件与配套清理 |
| --- | --- | --- | --- |
| `TRACK_ENTITY_PROPERTY` 与 Observer 路径回调 | 仅为关注者分发更新阶段的路径通知；`core_rust/src/parser.rs` 使用 | 使用上游 interest 分发宏；上游 `ENTITY_FIELD_UPDATES` 返回更完整的数据且覆盖创建 | 下游完成上游回调迁移，或上游提供满足需求的路径通知；同时删除 flag、trait 默认方法、`Rc<RefCell<_>>` 转发、svc 调用和宏生成代码 |
| `#[on_entity_properties_changed]`、参数识别与 interest 推导 | 把下游 handler 接到 trait 回调，自动启用实体状态和私有 interest；支持 context/entity/path 参数，拒绝旧过滤参数 | 沿用上游 observer 宏框架，不复制整个宏实现 | 全部 handler 改用上游入口后，删除宏入口、生成分支、辅助函数及 `is_field_paths_type`；下游和示例无旧引用 |
| `FieldPath` 公开性与逐层 re-export | 提供可复制、可哈希的路径键；下游 `parser.rs`、`entity_output.rs` 用于增量字段和元数据缓存 | 原路径结构、Hash/Eq、解析算法来自上游；本地不扩大 prelude | 下游缓存与协议所需路径身份改用上游公共类型（如数值路径），且不再引用此类型；删除相关 re-export 并恢复上游可见性 |
| `Entity::get_property_by_field_path` | 下游 `entity_output.rs` 在过滤后读取最终状态值 | 仅包装上游内部 `get_property_by_path`，无重复查找实现 | 下游使用上游公共路径读取接口，或在语义核对后改用更新数据中的值；所有调用迁移后删除 wrapper |
| `Class::field_name_for_path` | 元数据缓存未命中时解析字段名，用于过滤和 `changedFields` 输出 | 复用上游 serializer 的名称解析与缓存 | 从上游更新元数据或其他公共 schema 接口获取名称，过滤和输出仍正确后删除；不要求必须先取消字段名协议 |
| `Class::field_type_for_path` | 元数据缓存未命中时获取 schema 类型，供字段元数据和导出编码使用 | 复用上游 serializer 类型查询 | 下游从上游公共元数据取得同等 schema 类型，所有调用迁移后删除；不能用 decoded value type 自动代替 schema type |
| `FieldReader::paths_count` 与 `field_paths()` | 记录上游最近一次解码的路径数量，让轻量回调直接借用已有缓冲区；仅 svc 调用 | 路径解析和两条字段解码路径均使用上游原实现；没有第二套解码循环 | 轻量回调移除或改用上游提供的路径切片后，一起删除计数、初始化、赋值和 accessor |
| svc 中的路径通知 | 更新解码、上游 entity observer 后分发路径；创建/删除不调用 | 保留上游创建、更新、删除和 feature 分支 | 迁移回调时删除整段本地分发；不得改上游创建/删除语义来伪装兼容 |
| bit 唯一性测试 | 防止私有 flag 与上游新增 flag 冲突 | 遍历 bitflags 声明列表，补充上游未覆盖的 fork 约束 | fork 不再声明私有 flag，或上游已有覆盖全部声明的等价检查时可移除；重叠别名不能被迭代器跳过 |
| 批量路径共享 observer 测试 | 检查宏推导与 `Rc<RefCell<_>>` 转发不会丢路径或打乱顺序 | 使用上游宏、context、entity 和共享 observer 机制 | 路径回调整体移除后删除；不能据此声称已覆盖真实录像的创建/更新/删除全部语义 |
| `scripts/release-tag.sh` | 人工发布定制分支时推送分支并创建、推送 tag；解析器不调用 | 独立脚本，不修改上游发布实现 | 不再发布 fork tag，或改用覆盖相同需求的上游/统一发布流程后可删除；脚本存在不代表获准执行，本次未执行 |
| 本分支 5 份说明文档 | 当前功能、更新规范、比较基线、同步历史和优化方向 | 与上游 README 分离，不覆盖上游通用文档 | fork 退役且无同步/发布维护需求时可归档；当前基线仅在停止同步后移除，历史记录按追溯需求保留 |

路径通知的默认空实现目前还带有历史遗留的 `#[cold]` / `#[inline(never)]` 属性，
这不是新增功能，也不是语义依赖。未有性能对照证据，不据此宣称有性能收益；下次改该方法时可单独评估移除。
少量注释折行、空行差异也不构成功能，后续触及对应区域时应尽量贴近上游，避免制造格式往返。

## 删除前的检查门槛

1. 用 `rg` 核对主仓库和本仓库调用；外部发布消费者需由维护者确认，源码扫描不能证明所有外部使用均已消失。
2. 明确替代接口的生命周期、写入顺序、重复/同值写入和最终状态读取是否一致。
3. 保持 Node 的字段名恢复、过滤和二进制协议元数据一致；不因减少 fork API 直接删除业务需要的字段。
4. 对运行时迁移执行默认/全部 feature 测试、下游编译，并串行核对 native 与 Node/wasm；涉及热路径额外分配时再做串行性能对照。
5. 验证通过后，整组删除无调用的 API、flag、helper、测试和文档描述，并独立提交。

## 最小化入侵原则

- 能使用上游能力时优先使用上游能力
- 上游已有等价实现时删除本地重复实现
- 上游只有相似能力时让本地实现靠拢上游接口
- 只保留主项目真实依赖且上游尚未覆盖的能力
- 不为使用方便扩大上游 `prelude` 或公共 API
- 能修改下游完成的适配，不继续扩大 parser fork
- 不修改上游已有 flag、协议或公共语义来迁就本分支

当前优先收缩方向见 `OPTIMIZATION_DIRECTIONS.md`。

## 最新上游同步摘要

- 日期：`2026-12-01`
- 合并前基线：`b1b1d504a29267e15b4d925126ddfa1f1e6b746d`
- 已合并 `origin/master`：`28241689e75fdee539009dac211e5b7feab24b70`
- merge commit：`716f4020c07e76862f6bff557f83e2dad43cb735`
- 上游版本：`0.6.0`，新增 64 个提交
- 主要变化：inspector、字段更新捕获、raw packet observer、full packet snapshot、reflection、protobuf 和解码修复
- 5 处文件冲突：宏入口、observer 宏、entity 导入、svc 更新链路和字段 reader
- 保留上游 `read_fields` / `read_fields_with` / `read_paths` 实现；本地仅记录最近读取的路径数量并暴露内部切片
- 保留当前下游依赖的轻量批量路径回调，私有 interest 调整为 `1 << 22`
- 合并后收缩提交：`66a724fd7e77bc86fc848892270e8efd04c62f50`；回调直接借用上游路径缓存，移除每次更新的额外 `Vec<FieldPath>` 分配

## 上游能力复用评估

上游 `entity-field-updates` 支持 `#[on_field_update]` 和 `EntityFieldUpdate`，
回调发生在创建及更新阶段，包含路径、字段名、类型和前后值；捕获时会构造字符串并克隆值。
当前下游仍依赖仅更新阶段的 `&[FieldPath]`，在字段过滤后读取最终值，并缓存字段元数据。
直接替换需要下游适配创建语义和路径缓存，并验证额外分配对 native / wasm 性能的影响。
因此保留这部分最小增量；字段解码、全量字段枚举与通用解析继续复用上游。

## 0.6.0 逐项替代核对

本节仅是源码检查结论，未启用下游 feature 或实施运行时迁移。

| 当前本地能力 | 可用的上游能力 | 替代结论 |
| --- | --- | --- |
| 批量路径回调、私有 interest 和 observer 宏 | `entity-field-updates` feature、`#[on_field_update]` 的 `&[EntityFieldUpdate]` 批量形式、`ENTITY_FIELD_UPDATES` | 能覆盖批量写入通知需求；需适配创建/更新区分、调用顺序和时间戳后整组替换 |
| `FieldPath` 公开及缓存键 | `EntityFieldUpdate.path: Vec<u16>`，全量 `EntityField.path` 同样为数值路径 | 数值路径可作为下游 HashMap 键；已有全量导出使用斜杠拼接数值路径，迁移增量时需维持相同字符串和字段字典身份 |
| `field_name_for_path` | `EntityFieldUpdate.name` | 上游已提供相同 serializer 名称，不必再新增映射；handler 和缓存迁移后删除本地查询方法 |
| `field_type_for_path` | `EntityFieldUpdate.field_type` | 上游已提供 schema 类型；迁移后删除本地查询方法，无需先改 Node 字段名协议 |
| `get_property_by_field_path` | `Entity::get_property(&update.name)`，或经语义核对使用 `update.after` | 前者可按名称读取最终状态，需核对名称回查与成本；后者是单次写入值，重复路径或父子覆盖时不能未经核对当成最终状态 |
| `paths_count` / `field_paths()` | 上游更新记录自带数值路径 | 随本地轻量回调整组移除后恢复上游 reader，不再需要私有 accessor |
| 全量实体枚举 | `Entity::fields()` / `EntityField` | 已复用；没有待替换的本地全量枚举算法 |

### 不能直接换一个宏名称的原因

- 上游字段回调在 `read_entity_fields` 内执行，随后才触发 `on_entity(Created/Updated)`；本地路径回调在 `on_entity(Updated)` 后执行。
- 下游 `on_entity_create` 不仅处理创建/删除，还会在 `CDOTAGamerulesProxy` 更新后同步游戏时间。若直接在上游字段回调输出事件，可能读取同步前的时间戳。
- 可在下游暂存本次上游写入的必要数据，等同一操作的 `on_entity` 明确为 Updated、并完成时间同步后再处理；Created 分支丢弃增量，仍使用上游完整创建状态。该方案需要实现和验证，不要求上游增加事件类型字段。
- 应保持写入路径顺序；最终值可评估按上游名称读取，或明确处理多次写入、父子路径覆盖，不能简单把所有 `after` 当成最终值。
- 上游 `wants_entity_field_updates(&self)` 没有 entity 参数；宏的 class/field 过滤在捕获完写入后执行。因此它不能消除按 class 排除对象时已经发生的路径、字符串和前后值构造。
- 当前下游只启用 `dota`，迁移需显式启用 `entity-field-updates`，并更新路径缓存键及导出调用。

### 检查结论

上游在功能上已覆盖本分支新增能力的主要信息需求；不存在“必须永久保留整套私有 API”的结论。
若目标是进一步缩小 fork，可优先在主仓库做上游回调适配，验证后整组删除本地运行时增量。
目前没有可在保持下游源码不变时直接删除的运行时接口；额外捕获成本尚未实测，不能将其描述为已证实的性能退化。

## 当前验证状态

以下全量测试和录像结果来自前两阶段。当前文档复核仅修正测试实现，未改运行时代码；本轮格式检查及 `cargo test --all-features observer_interest_bits_are_unique` 已通过。

- `cargo fmt --all -- --check`：通过
- `cargo test`：42 单元测试通过；61 doc tests 通过 / 12 ignored
- `cargo test --all-features`：48 单元测试通过；65 doc tests 通过 / 12 ignored
- 新增回归验证：interest bit 唯一、共享 observer 的批量路径回调
- 主项目 `cargo check --manifest-path core_rust/Cargo.toml`：通过
- `8817110736.dem` native release 解析：通过（退出码 0）；移除路径复制前后均为 422,638 个事件、52,738,179 字节，事件分类计数一致
- Node / wasm：本次未执行

## 2026-12-01 文档与差异复核

- 检查对象：`origin/master=28241689` 与定制分支 `66a724f`，同时检查本轮工作区变更。
- 相对上游共有 17 个差异文件：11 个 Rust 源码/测试文件、5 份文档和 1 个发布脚本。
- 本地没有另写字段解码、protobuf 或全量字段枚举；必要增量集中于路径通知、公开边界和下游元数据读取。
- 下游使用证据：`core_rust/src/parser.rs` 的 handler；`entity_output.rs` 的路径缓存、取值和名称/类型查询；`batch_encoder.rs` 的字段映射字典。
- 全量快照已用 `Entity::fields()`；Node 仍有 `LastTickEntities` 消费代码，但这不构成继续保留私有字段名/类型 API 的独立理由。
- 上游 `EntityFieldUpdate` 能提供路径、名称、schema 类型及值，有迁移收缩空间；本轮未做下游迁移或性能对照，不宣称所有本地 API 都无法替代。
- 发现并修正检查盲点：bitflags `iter_names()` 跳过完全重叠别名，唯一性测试改为遍历全部声明。
- 原有 native 事件/字节计数对照只证明所选录像的这些统计一致，不证明所有值逐项相等或所有生命周期场景已覆盖。
- Node/wasm 和外部发布消费者尚未验证；本轮不删除现有运行时能力。
