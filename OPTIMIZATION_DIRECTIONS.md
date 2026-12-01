# 当前优化方向

本文件只保留当前行动项；同步历史见 `ON_ENTITY_PROPERTY_CHANGED_HISTORY.md`，
完整能力、依赖和删除条件见 `ON_ENTITY_PROPERTY_CHANGED.md`。旧版优化记录中的签名、bit 和快照结论不再作为当前依据。

## 当前基线与已完成收缩

- 上游：`28241689` / `0.6.0`；合并：`716f402`。
- 合并后优化：`66a724f`，路径回调借用上游 reader 缓冲区，取消额外路径 Vec。
- 全量枚举使用上游 `Entity::fields()`；字段解码沿用上游普通与捕获实现。
- 当前私有 flag：`TRACK_ENTITY_PROPERTY = 1 << 22`。

## 下一步优先评估上游字段更新回调

上游 `entity-field-updates` / `#[on_field_update]` / `EntityFieldUpdate` 已具备批量路径、名称、schema 类型和前后值。
应在下游适配中评估能否用它移除本地路径通知及附属 API，不能再笼统认为“只有协议取消字段名才能删字段名映射”。

按以下顺序核对：

1. 创建与更新的区分：上游两者都会回调，且早于 `on_entity`；下游可暂存必要数据，在 Updated 生命周期处理及游戏时间同步后再消费，Created 丢弃增量。
2. 显式写入顺序、同值写入、重复路径和最终状态读取是否符合现有协议；评估 `Entity::get_property(&update.name)`，不能无条件用 `after` 替代最终状态。
3. 路径缓存键可迁移到上游 `Vec<u16>`；名称和 schema 类型直接取 `EntityFieldUpdate`，保持已有斜杠路径字符串和字段字典身份。
4. 上游捕获会为写入构造路径、名称、类型和前后值；与当前按 class 跳过、缓存元数据、字段过滤后取值的方案做串行性能对照。
5. native 与 Node/wasm 行为一致且成本可接受后，再整组移除私有 flag、宏、trait 回调、路径公开边界、wrapper 和 reader helper。

上游 `wants_entity_field_updates` 没有 entity 参数，class/field 宏过滤发生在捕获后，无法避免被排除 class 的捕获分配。本轮仅完成源码与依赖检查，未做上述下游迁移，不把潜在分配成本当作实测回归。

## 快照与协议

- `core_rust/src/entity_output.rs` 的全量快照已使用 `Entity::fields()`，不重复安排这项迁移。
- Node store 和 preprocessor 仍有 `LastTickEntities` 的消费；是否删除需检查当前业务用途。
- `changedFields` 仍按字段名恢复，二进制协议仍有 class/field path 映射字典。
- 快照是否保留、字段名输出是否保留、私有 API 是否保留是不同问题；上游能提供元数据时不必先改业务协议才能收缩 fork。

## 每轮检查要求

- 第一阶段只做必要合并与兼容，验证后按授权提交一次；第二阶段再检查收缩，按授权独立提交。
- 每项本地增量必须写明作用、调用方、上游替代评估和可删除条件，包括内部 helper、测试与发布脚本。
- 优先改下游适配以复用上游，避免扩展 parser 公共 API 或复制解码逻辑。
- `#[cold]` / `#[inline(never)]` 历史属性和格式差异没有已证实的必要性，后续相关修改中单独收缩，不混进上游冲突解决。
- 发布脚本仅在明确授权发布时使用；不再需要 fork tag 发布后可以删除。
