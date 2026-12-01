# 优化方向整理

本文档只记录当前这条 `on_entity_property_changed` 分支后续应优先推进的优化方向，便于和 `ON_ENTITY_PROPERTY_CHANGED.md` 中的功能说明分离维护。

## 2026-12-01 基线更新与复用评估

当前上游目标为 `28241689` / `0.6.0`。

- 直接采用上游字段 reader 的路径解析和普通 / 捕获解码实现，本地不维护重复解码循环
- 上游 `Entity::fields()` 继续负责全量枚举
- 新增 `EntityFieldUpdate` 包含路径、名称、类型、前后值，并覆盖创建和更新
- 当前下游仅需要更新阶段路径集合，先过滤再取值，并缓存元数据；不直接启用全量捕获以替代轻量通知
- 若后续迁移到上游回调，应先适配下游创建语义及路径缓存，再串行验证 native / wasm 的行为和分配开销
- 当前私有 interest 为 `1 << 22`，不得沿用下文历史记录中的旧值
- 下文 `LastTickEntities` / 字段名协议属于历史分析；调整前以主仓库当前代码和规范为准

## 2026-10-07 基线更新

在 `2026-10-07` 抓取远端并合并最新 `origin/master` 后，已确认：

- 上游新增 11 个提交，版本更新到 `0.5.9`
- 上游新增 Deadlock combat log 支持，并更新 protobuf、message map 和 OpenDota 示例
- 上游修复 CS2 `QAngleDecoder` 以及多类 `fixed8` 字段的编解码
- `b1b1d50` 新增 enum 和 handle 的 `fixed8` 支持，可能修复新 Dota 2 录像因 bitstream 错位产生异常 entity index 的问题
- 本次 merge 的两处内容冲突已按“保留必要属性变更能力、优先吸收上游通用实现”的原则解决
- 本分支私有的 `TRACK_ENTITY_PROPERTY` 已从与上游 Deadlock combat log 冲突的 `1 << 18` 调整到 `1 << 19`
- 后续同步上游如涉及 `Interests`，必须人工检查所有 flag 的 bit 唯一性；冲突时优先移动本分支私有 flag
- 当前分支的属性变更语义和必要公开 API 均保持不变
- 上游 workspace 的格式检查、单元测试和 doc tests 均通过
- `9032881092.dem` native 验证已通过，详见当前功能文档的历史记录

因此当前优化方向不变：

- 继续保留主流程仍需的属性变更能力：
  - `TRACK_ENTITY_PROPERTY`
  - `#[on_entity_properties_changed]`
  - `FieldPath` 的对外可见性
  - `Entity::get_property_by_field_path(&FieldPath)`
- 下一轮优先收缩目标仍然是主仓库侧依赖：
  - `onStart.Extra.LastTickEntities` 的全量实体快照链路
  - `changedFields` 按字段名导出的协议
- 只有当主仓库不再依赖字段名导出后，才继续评估移除：
  - `Class::field_name_for_path(&FieldPath)`
  - `Class::field_type_for_path(&FieldPath)`

## 2026-07-13 基线更新

在 `2026-07-13` 抓取远端并合并最新 `origin/master` 后，已确认：

- 上游这次新增 3 个提交，版本更新到 `0.5.8`
- 上游新增 game event definitions 导出能力
- 上游重构 demo writer，将命令处理和运行逻辑拆分到 `writer/commands.rs`、`writer/runner.rs`
- 本次 merge 没有内容冲突，也没有改变当前分支的属性变更语义
- 当前分支属性变更相关热点文件没有被触碰：
  - `source2-demo/src/parser/demo/svc.rs`
  - `source2-demo/src/parser/observer.rs`
  - `source2-demo-macros/src/observer_impl.rs`

因此当前优化方向不变：

- 继续保留主流程仍需的属性变更能力：
  - `TRACK_ENTITY_PROPERTY`
  - `#[on_entity_properties_changed]`
  - `FieldPath` 的对外可见性
  - `Entity::get_property_by_field_path(&FieldPath)`
- 下一轮优先收缩目标仍然是主仓库侧依赖：
  - `onStart.Extra.LastTickEntities` 的全量实体快照链路
  - `changedFields` 按字段名导出的协议
- 只有当主仓库不再依赖字段名导出后，才继续评估移除：
  - `Class::field_name_for_path(&FieldPath)`
  - `Class::field_type_for_path(&FieldPath)`

## 2026-07-06 基线更新

在 `2026-07-06` 抓取远端并合并最新 `origin/master` 后，已确认：

- 上游这次新增 7 个提交，版本更新到 `0.5.7`
- 上游新增 `Entity::fields()` / `EntityField`，已经覆盖“枚举实体当前全量字段、字段名、schema type、当前值”的通用检查场景
- 上游新增 `FieldValue::type_name()`、baseline inspection helper、`Context::previous_tick()` 和 reader re-export
- 本次 merge 没有内容冲突，也没有改变当前分支的属性变更语义

本次已按“能用主 `master` 功能则优先用主 `master`”的原则完成一项收缩：

- 全量实体快照/检查场景改用上游 `Entity::fields()`
- 内部 `FieldReader::field_paths(count)` 继续保留，因为属性变更回调仍需要传递本次 packet 的变更 `FieldPath`

因此当前仍应优先把精力放在主仓库侧依赖收缩，而不是继续扩大 parser fork 差异：

- 继续保留主流程仍需的属性变更能力：
  - `TRACK_ENTITY_PROPERTY`
  - `#[on_entity_properties_changed]`
  - `FieldPath` 的对外可见性
  - `Entity::get_property_by_field_path(&FieldPath)`
- 下一轮优先收缩目标仍然是主仓库侧依赖：
  - `onStart.Extra.LastTickEntities` 的全量实体快照链路
  - `changedFields` 按字段名导出的协议
- 只有当主仓库不再依赖字段名导出后，才继续评估移除：
  - `Class::field_name_for_path(&FieldPath)`
  - `Class::field_type_for_path(&FieldPath)`

## 2026-06-30 基线更新

在 `2026-06-30` 抓取远端并合并最新 `origin/master` 后，已确认：

- 上游这次新增 2 个提交：
  - `28dd239` `Update protobufs`
  - `9909e36` `0.5.6`
- 本次更新主要集中在版本号和 protobuf 定义/生成物刷新
- 当前分支属性变更相关热点文件没有被触碰：
  - `source2-demo/src/parser/demo/svc.rs`
  - `source2-demo/src/parser/observer.rs`
  - `source2-demo/src/reader/field/mod.rs`
- 本次 merge 没有内容冲突，也没有改变当前分支的属性变更语义
- 本次不需要新增兼容修复，当前优化方向不变

因此当前仍应优先把精力放在主仓库侧依赖收缩，而不是继续扩大 parser fork 差异：

- 继续保留主流程仍需的属性变更能力：
  - `TRACK_ENTITY_PROPERTY`
  - `#[on_entity_properties_changed]`
  - `FieldPath` 的对外可见性
  - `Entity::get_property_by_field_path(&FieldPath)`
- 下一轮优先收缩目标仍然是主仓库侧依赖：
  - `onStart.Extra.LastTickEntities` 的全量实体快照链路
  - `changedFields` 按字段名导出的协议
- 只有当主仓库不再依赖这些链路后，才继续评估移除：
  - `Class::field_name_for_path(&FieldPath)`

## 2026-06-29 基线更新

在 `2026-06-29` 合并最新 `origin/master` 后，已确认：

- 上游这次只新增 1 个提交：
  - `12a5bb1` `Use checked read for entity cmd (#15)`
- 本次更新只触碰 `source2-demo/src/parser/demo/svc.rs`
- 具体变更是 entity cmd 读取从 `read_bits_unchecked(2)` 改为 `read_bits(2)`
- 本次 merge 没有内容冲突，也没有改变当前分支的属性变更语义
- 本次不需要新增兼容修复，当前优化方向不变

因此当前仍应优先把精力放在主仓库侧依赖收缩，而不是继续扩大 parser fork 差异：

- 继续保留主流程仍需的属性变更能力：
  - `TRACK_ENTITY_PROPERTY`
  - `#[on_entity_properties_changed]`
  - `FieldPath` 的对外可见性
  - `Entity::get_property_by_field_path(&FieldPath)`
- 下一轮优先收缩目标仍然是主仓库侧依赖：
  - `onStart.Extra.LastTickEntities` 的全量实体快照链路
  - `changedFields` 按字段名导出的协议
- 只有当主仓库不再依赖这些链路后，才继续评估移除：
  - `Class::field_name_for_path(&FieldPath)`

## 2026-06-16 基线更新

在 `2026-06-16` 合并最新 `origin/master` 后，已确认：

- 上游新增 3 个提交：
  - `f0416aa` `0.5.3`
  - `f93bd96` `Implement rewrite_demo_message macro`
  - `5dd12b5` `0.5.4`
- 本次更新主要集中在版本号、demo message rewriter 宏和对应测试
- 本次 merge 没有内容冲突，也没有改变当前分支的属性变更语义
- 本次不需要新增兼容修复

因此当前优化方向不变：

- 继续保留主流程仍需的属性变更能力：
  - `TRACK_ENTITY_PROPERTY`
  - `#[on_entity_properties_changed]`
  - `FieldPath` 的对外可见性
  - `Entity::get_property_by_field_path(&FieldPath)`
- 下一轮优先收缩目标仍然是主仓库侧依赖：
  - `onStart.Extra.LastTickEntities` 的全量实体快照链路
  - `changedFields` 按字段名导出的协议
- 只有当主仓库不再依赖这些链路后，才继续评估移除：
  - `Class::field_name_for_path(&FieldPath)`

## 2026-06-08 基线更新

在 `2026-06-08` 合并最新 `origin/master` 后，已确认：

- 上游这次更新没有改变当前分支的属性变更语义
- 当前真正受影响的只有两处：
  - `FieldPath` 的可见性：上游希望收回成 `pub(crate)`，当前分支仍需继续公开
  - `field_name_for_path(...)` 的返回值边界：上游内部返回类型变为 `Rc<str>`，当前分支继续对外返回 `String`

同时也重新确认了主仓库 `/Volumes/SamsungExtra/dota_dem_parser_rust` 的真实依赖：

- 现在还不能直接退掉：
  - `TRACK_ENTITY_PROPERTY`
  - `#[on_entity_properties_changed]`
  - `FieldPath` 的对外可见性
  - `Entity::get_property_by_field_path(&FieldPath)`
- 现在还不适合立刻删，但应作为下一轮优先收缩目标：
  - `Class::field_name_for_path(&FieldPath)`

原因不是 parser fork 自己需要这些附加 API，而是主仓库当前仍然保留：

- `onStart.Extra.LastTickEntities` 的全量实体快照链路
- `changedFields` 仍按字段名导出的协议

因此后续“最小化改动”的重点，仍应优先放在主仓库侧收缩依赖，而不是先继续压缩 parser fork 的底层实现。

同日又完成了一轮“表面积收缩”：

- 删掉了 `source2-demo-macros/src/lib.rs` 中与 `on_entity_properties_changed` 相关的大段说明
- 取消了 `source2_demo::prelude::*` 对 `FieldPath` 的额外导出
- 主仓库改为显式导入 `source2_demo::FieldPath`

这次收缩进一步确认了后续默认规则：

1. 说明尽量写在当前仓库自建文档中
2. 上游源码里的新增注释尽量保持最薄
3. 下游优先显式导入，不为了使用方便继续扩大上游公共导出
4. 只在主流程确实需要时，才扩大 parser 的公开 API 或公共入口

## 当前原则

- 优先通过“新增”实现能力，尽量避免直接修改上游现有源码
- 纯新增文件可以保留，例如文档、脚本、辅助说明
- 只有在当前主流程确实必须时，才修改 `source2-demo` 现有源码
- 如果必须修改现有源码，优先选择改动面最小、侵入性最低的实现

## 当前状态

相对 `origin/master`，当前分支已经删除：

- 单字段 `on_entity_property_changed`
- `class_pattern` / `property_pattern`
- `regex` 依赖

当前保留的核心能力是：

- `TRACK_ENTITY_PROPERTY`
- `#[on_entity_properties_changed]`
- `Entity::get_property_by_field_path(&FieldPath)`
- `FieldReader::field_paths(count)`
- `Class::field_name_for_path(&FieldPath)`
- `Class::field_type_for_path(&FieldPath)`
- `FieldPath` 的对外可见性

其中对外公开 API 目前是：

- `Interests::TRACK_ENTITY_PROPERTY`
- `#[on_entity_properties_changed]`
- `FieldPath`
- `Entity::get_property_by_field_path(&FieldPath)`
- `Class::field_name_for_path(&FieldPath)`
- `Class::field_type_for_path(&FieldPath)`

其中内部辅助接口目前是：

- `FieldReader::field_paths(count)`

## 优先优化方向

### 1. 优先检查 `LastTickEntities`

当前主仓库仍然通过 `onStart` 的全量实体快照使用 `LastTickEntities`。

应优先检查：

- 主仓库是否还真正需要 `LastTickEntities`
- Node 侧是否还真正消费 `LastTickEntities`

如果两边都不再需要，应优先删除这条链路。

### 2. 如果需要保留 `LastTickEntities`，优先改用上游 `Entity::fields()`

如果 `LastTickEntities` 仍需保留，应继续评估：

- 主仓库是否能直接改用上游 `Entity::fields()`
- 是否还能减少对 `Class::field_name_for_path(...)` / `Class::field_type_for_path(...)` 的依赖
- 如果 `LastTickEntities` 最终可以删除，则优先删除整条快照链路

### 3. 暂时保留 `Class::field_name_for_path(...)`

当前主仓库对外导出的增量更新协议仍然是：

- `changedFields: { fieldName: value }`

在这个协议不变的前提下，仍然需要：

- `FieldPath -> 字段名`

因此当前不应优先删除 `Class::field_name_for_path(...)`。

### 4. 只有当导出协议变化时，再评估移除字段名映射

如果未来主仓库不再按字段名导出，或者导出协议改成直接传路径/索引，再继续评估：

- 是否还能移除 `field_name_for_path(...)`
- 是否还能进一步减少 `FieldPath` 相关公开能力

## 评估顺序

建议按下面顺序推进，而不是同时改多处：

1. 检查并确认 `LastTickEntities` 是否可删除
2. 如果不能删除，优先把全量实体快照路径改到上游 `Entity::fields()`
3. 再判断 `field_name_for_path(...)` / `field_type_for_path(...)` 是否还能移除
4. 最后才评估更深层的导出协议调整

## 当前判断

按当前主仓库和 Node 侧实现来看：

- `LastTickEntities` 仍在被真实消费，不只是历史文档残留
- 全量实体快照/检查场景已改用上游 `Entity::fields()`
- `field_name_for_path(...)` 主要是当前增量导出协议还在用

因此当前最值得优先验证的，不是继续改底层 observer，而是：

- 先从主仓库侧确认 `LastTickEntities` 是否还能继续保留；如果必须保留，优先改用上游 `Entity::fields()`
