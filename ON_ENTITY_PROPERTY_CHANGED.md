# `on_entity_properties_changed` 当前分支说明

本文档只描述 `on_entity_property_changed` 分支当前仍有效的功能和相对上游保留的最小差异。

- 上游更新流程：[`UPSTREAM_UPDATE_WORKFLOW.md`](UPSTREAM_UPDATE_WORKFLOW.md)
- 当前比较基线：[`UPSTREAM_BASELINE.md`](UPSTREAM_BASELINE.md)
- 精简同步历史：[`ON_ENTITY_PROPERTY_CHANGED_HISTORY.md`](ON_ENTITY_PROPERTY_CHANGED_HISTORY.md)
- 后续收缩方向：[`OPTIMIZATION_DIRECTIONS.md`](OPTIMIZATION_DIRECTIONS.md)

旧版单字段回调、regex 过滤、旧 compare 口径和旧同步步骤均不再有效。

## 当前目标

在尽量复用上游实现的前提下，为 `source2-demo` 补充 entity 更新时的批量属性变化通知，
供下游只处理本 packet 实际变化的字段。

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
- entity 更新时一次回调返回本 packet 的全部变化 `FieldPath`
- entity 删除时不触发属性变化回调
- 回调读取到的是更新后的 entity 状态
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

这些能力目前仍被主项目用于 entity 增量输出。上游提供等价能力前不能直接删除。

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

每次同步上游后应重新通过 `git diff origin/master...HEAD` 核对这份清单，不应机械沿用。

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
- 合并后收缩：回调直接借用上游路径缓存，移除每次更新的额外 `Vec<FieldPath>` 分配；作为合并后的独立优化提交

## 上游能力复用评估

上游 `entity-field-updates` 支持 `#[on_field_update]` 和 `EntityFieldUpdate`，
回调发生在创建及更新阶段，包含路径、字段名、类型和前后值；捕获时会构造字符串并克隆值。
当前下游仍依赖仅更新阶段的 `&[FieldPath]`，在字段过滤后读取最终值，并缓存字段元数据。
直接替换需要下游适配创建语义和路径缓存，并验证额外分配对 native / wasm 性能的影响。
因此保留这部分最小增量；字段解码、全量字段枚举与通用解析继续复用上游。

## 当前验证状态

- `cargo fmt --all -- --check`：通过
- `cargo test`：42 单元测试通过；61 doc tests 通过 / 12 ignored
- `cargo test --all-features`：48 单元测试通过；65 doc tests 通过 / 12 ignored
- 新增回归验证：interest bit 唯一、共享 observer 的批量路径回调
- 主项目 `cargo check --manifest-path core_rust/Cargo.toml`：通过
- `8817110736.dem` native release 解析：通过（退出码 0）；移除路径复制前后均为 422,638 个事件、52,738,179 字节，事件分类计数一致
- Node / wasm：本次未执行
