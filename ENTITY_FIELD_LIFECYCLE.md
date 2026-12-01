# 实体字段生命周期与输出时序

本文记录 `source2-demo 0.6.0 / 28241689` 与下游 `core_rust` 的实体字段契约。
适用于当前 `entity-field-updates` 迁移；后续同步上游、修改回调顺序或删除适配时必须核对。

- 当前功能与补丁边界：[ON_ENTITY_PROPERTY_CHANGED.md](ON_ENTITY_PROPERTY_CHANGED.md)
- 迁移验收：[UPSTREAM_MIGRATION_STANDARD.md](UPSTREAM_MIGRATION_STANDARD.md)
- 上游更新流程：[UPSTREAM_UPDATE_WORKFLOW.md](UPSTREAM_UPDATE_WORKFLOW.md)

## 最重要的约定

上游字段写入通知和业务实体增量事件是两个阶段。
上游在一次实体操作的字段全部解码后通知字段写入，随后才通知 Created/Updated。
下游先暂存字段元数据，再在 Updated 生命周期处理完成游戏时间同步后读取最终实体值并输出。
Created 只输出完整创建事件，Deleted 不输出字段增量。

这里的“最终值”指**本次实体操作全部写入完成后的状态**，不是整帧或整场比赛结束后的状态。
同一 tick 内不同实体操作仍各自处理，不合并到帧末。

## 层次与职责

| 层次 | 负责什么 | 不应承担什么 |
| --- | --- | --- |
| 上游 parser | 解码、维护 Entity 状态，提供 EntityFieldUpdate，发出字段与实体生命周期通知 | 下游 GameTime 和业务事件格式 |
| fork 捕获前过滤补丁 | 在元数据分配前询问观察者是否需要这个实体的字段写入 | 硬编码业务类型黑名单、修改实体解码与状态维护 |
| 下游 DemAnalyzer | 配置过滤、同步游戏时间、协调生命周期与业务输出 | 重新实现上游字段解码 |
| 下游 EntityOutputState | 缓存字段元数据、暂存单次批次、校验实体身份、读取最终值并组装 payload | 把单次写入的 after 无条件当成最终状态 |
| core_node / JS 消费端 | 解码现有协议、维护实时实体状态、派生业务事件 | 依赖 fork 私有 FieldPath 或旧回调 |

`entity-field-updates`、`EntityFieldUpdate`、`#[on_field_update]` 和
`#[wants_entity_field_updates]` 均由上游提供。
`#[filter_entity_field_updates]` 是 fork 的唯一运行时扩展。

## 更新：迁移前与现在

迁移前的自建通知只在 entity_updated 中调用，且位于 Updated 通知之后。
迁移后使用上游字段通知，该通知位于 Created/Updated 之前，因此需要下游暂存。

| 顺序 | 迁移前：私有路径通知 | 现在：上游字段通知 |
| --- | --- | --- |
| 1 | 解码并应用本次全部字段写入 | 解码并应用本次全部字段写入，同时捕获上游字段记录 |
| 2 | 通知 Updated；下游对游戏规则实体同步 GameTime | 通知 on_field_update；下游缓存/暂存字段元数据，不输出增量 |
| 3 | 通知私有 on_entity_properties_changed，传数值路径 | 通知 Updated；下游对游戏规则实体同步 GameTime |
| 4 | 下游按路径读取操作结束后的值，输出增量 | 下游消费暂存批次，按上游名称查询操作结束后的值，输出增量 |

迁移保留原有输出内容和时间顺序；改变的是接收字段信息的接口及下游协调方式。
旧私有宏、flag、公开 FieldPath 和路径查询 wrapper 已删除。

```mermaid
sequenceDiagram
    participant P as 上游 parser
    participant E as Entity 状态
    participant A as 下游 DemAnalyzer
    participant O as EntityOutputState
    participant B as 业务事件输出
    P->>E: 解码并应用本次全部写入
    P->>A: on_field_update(entity, updates)
    A->>O: 暂存实体身份与有序元数据引用
    P->>A: on_entity(Updated, entity)
    Note over A: 若为 CDOTAGamerulesProxy，先同步 GameTime
    A->>O: 单次取出该实体的暂存批次
    O->>E: get_property(name) 读取最终状态
    O-->>A: 增量 payload（可为空）
    A->>B: 使用当前 GameTime 输出增量
```

图示针对启用字段增量输出的正常正向解析器；没有可输出字段时不产生空增量事件。
关闭增量输出时，符合字段过滤条件的更新只标记 runtime entity cache 为 dirty，沿用原配置语义。

## 创建 Created

1. 上游设置 index、serial、class，并从 class baseline 初始化实体状态。
2. 应用创建操作携带的字段写入；启用且需要捕获时，上游也会发出字段回调。
   baseline 自身的解码不等同于这一批显式写入。
3. 下游字段回调可以暂存元数据，但不立即输出增量。
4. 上游通知 Created。下游按现有过滤规则输出完整创建事件。
5. 若为 CDOTAGamerulesProxy，下游随后同步 GameTime。
6. 丢弃创建阶段的暂存字段批次，不再输出额外的 onEntityUpdated。

**创建事件仍位于本次游戏规则时间同步之前**，与迁移前一致。
不能把“更新增量在时间同步后输出”的规则误用成所有创建事件也必须延后。

## 更新 Updated

1. 上游应用本次操作的全部写入；需要捕获时生成有序 EntityFieldUpdate 批次。
2. 字段回调将 classId + 数值路径映射为 CachedFieldMeta，暂存轻量 Rc 引用。
3. 上游通知 Updated。
4. 若为 CDOTAGamerulesProxy，下游先执行 sync_game_time_from_gamerules；其他实体使用当前已维护的 GameTime。
5. 取出并清空暂存批次，核对 index、serial、classId。
6. 对字段过滤通过的条目，以 entity.get_property(name) 读取最终状态；查询失败则跳过。
7. 生成现有协议的增量事件；字段全部被过滤或不存在时不输出空 patch。

必须保留显式写入顺序、重复路径和同值写入，不能随意排序、去重或改为“只输出值不同的字段”。
字段统计保持原行为：在字段级输出过滤之前记录；被实体类型整体排除的实体仍不进入该下游处理链。

## 删除 Deleted 与身份复用

上游先通知 Deleted，再将实体 index 标记为无效。删除没有字段解码批次。
下游通知阶段按配置输出删除事件，清理该 index + serial + classId 对应的实体快照和 dirty 标记，
并消费、丢弃任何暂存批次，不输出字段增量。

暂存不是跨实体或跨 tick 的队列，而是单次操作的一格数据：

- 只有 Updated 且身份完全匹配时返回字段。
- Created、Deleted 或身份不匹配时丢弃。
- 取出后立即清空，不能被消费两次。
- 同一个 index 被新 serial 的实体复用时，不能继承旧实体的暂存更新。

class 级元数据缓存可以跨实体复用，不在每次删除时清空。其内容是名称、类型、路径文本和固定配置下的过滤结果，
不保存实体值。前提是一次解析中 classId 的 schema 和过滤配置保持稳定；支持运行时变更配置或 schema 时须重新评估失效机制。

## 为什么不直接使用 after

上游每条 EntityFieldUpdate 包含：数值 path、name、field_type、before、after。
`after` 是对应**单次写入**产生的值；字段回调虽然在整批解码后才执行，记录里的 after 不会因此自动变成最终值。

例如，一个操作内同一路径先写入 10、再写入 20：两条记录的 after 分别是 10 和 20。
按原业务契约保留两个条目、逐条读取最终实体状态时，两条输出值均为 20。
父子字段覆盖、容器变化也可能让某条写入对应字段在操作结束后不存在，此时应跳过，不能用 after 补回。
该例说明接口语义差异，不表示所有录像都实际包含重复写入。

迁移前也是读取操作结束后的实体值。现在使用上游公开 get_property(name) 保持该语义；
上游 serializer 缓存名称到数值路径的查询结果，不是每次从头解析 schema。
仍有查询成本，但不能为省掉查询而未经业务契约调整就换用 after。

## 过滤和启动快照

- 启动 parser 用来提取末帧快照，不输出正常业务事件；通过上游 wants_entity_field_updates 关闭无用捕获。
  它仍解码和维护实体状态。
- 正向 parser 的捕获前 predicate 复用下游 runtime config 的类型过滤。
  所有感兴趣观察者均拒绝时走上游普通字段解码，不分配字段更新元数据。
- 另一观察者仍需要时，上游照常捕获；fork 只向需要的观察者分发。
- predicate 在捕获前和分发前执行，应只依赖 class 等稳定身份，不能依赖本次写入会改变的字段状态。
- 字段名称级过滤仍在下游；不能把“字段输出被过滤”理解成“该字段没有被解码或捕获”。

本补丁优化捕获成本，不改变上述 Created/Updated/Deleted 顺序，也不负责调整 GameTime。

## 典型边界示例

以下是顺序示意，数值不是某场录像的实测记录。

### 游戏规则时间从 100.0 更新到 100.1

1. 字段解码把 Entity 内的时间字段更新到 100.1。
2. 字段回调发生时，DemAnalyzer 自己维护的 GameTime 仍可能是 100.0；此处只暂存元数据。
3. Updated 通知中同步 GameTime，之后才输出该实体的字段增量。

如果把增量输出提前到步骤 2，字段值可能已是 100.1，事件外层 GameTime 却仍为旧值。
时间同步还可能触发秒边界、游戏开始等业务事件；这些事件与字段增量之间的先后关系也属于原有契约，
不能只核对最终时间数值，忽略事件顺序和 Index。

### 同一个 tick 更新实体两次

假设第一次操作把字段写为 10，第二次写为 20：

| 操作 | 本次操作后的实体值 | 下游行为 |
| --- | ---: | --- |
| 第一次 Updated | 10 | 消费第一次批次，按当时状态输出 10 |
| 第二次 Updated | 20 | 消费第二次批次，按当时状态输出 20 |

这与“同一次操作中先写 10、再写 20”不同。不能把暂存延长到 tick 结束，否则第一次事件也可能错误地读取成 20。

### 创建后立即更新，再删除并复用 index

```text
Created(index=12, serial=4)  → 完整创建事件，丢弃创建字段批次
Updated(index=12, serial=4)  → 本次增量事件，批次消费后清空
Deleted(index=12, serial=4)  → 删除事件，清理实体缓存，不输出字段增量
Created(index=12, serial=5)  → 新生命周期的完整创建事件
```

是否实际输出某个事件仍取决于现有类型/字段过滤及输出配置。
serial=5 的实体不能消费 serial=4 的暂存批次；也不能仅用 index 判断它们是同一个对象。

### 字段全部被过滤或已不存在

这次操作仍会更新上游 Entity。下游可以记录既有字段统计，但不应生成 changedFields 为空的业务增量事件，
更不能用旧快照或单条 after 把已不存在的字段补回来。

## 修改时容易破坏的约定

| 看似可简化的改动 | 会改变的语义 |
| --- | --- |
| 在 on_field_update 中直接输出增量 | 可能早于 GameTime 同步和其派生业务事件；还会误处理创建字段批次 |
| 暂存所有 updates，等 tick 结束再处理 | 把单操作最终状态变成帧末状态，丢失中间事件顺序 |
| 用 HashMap 汇总一次操作的字段 | 丢失显式写入顺序和重复路径 |
| 比较 before/after，相等就丢弃 | 丢失原本保留的同值显式写入 |
| 无条件输出 after | 单次写入值替代了操作最终值，且可能补回最终已不存在的字段 |
| 用 index 单独关联暂存和实体缓存 | index 复用时可能跨 serial/class 生命周期串数据 |
| 对被排除实体停止解码 | 改变上游维护的实体状态，影响后续解析和其他观察者 |
| 删除实体时连 class 元数据缓存也全部清空 | 不影响值正确性，但会失去其他同 class 实体可复用的元数据，增加重建成本 |

出现这些需求时，应先明确业务契约是否要改变，再更新实现和验收依据，不能作为无行为变化的整理混入。

## 什么时候可以删除适配

| 适配 | 可以删除的条件 |
| --- | --- |
| 暂存批次与身份校验 | 上游提供可在 Updated 时间同步后消费的同语义批次，或业务明确调整时序并通过完整回归 |
| 读取最终实体值 | 上游提供本次操作结束后的最终值、字段不存在语义及原有顺序；仅有 after 不够 |
| 捕获前过滤补丁 | 上游提供等价的捕获前实体/观察者过滤，或明确接受移除它的性能成本；具体清理清单见功能说明 |
| class 元数据缓存 | 协议不再需要这些映射，或上游提供可直接复用且成本可接受的稳定元数据引用 |

## 修改后的验证范围

- fork 的两项专属测试覆盖捕获过滤、共享转发、状态维护和多观察者分发，详见功能说明中的定向命令。
- 下游 pending_writes_are_consumed_only_for_updated_entities 覆盖 Created/Deleted 丢弃、重复路径顺序、引用复用、缺失最终值及单次消费。
- 下游 pending_writes_cannot_leak_to_another_entity_lifetime 覆盖身份不匹配；startup_snapshot_does_not_capture_unused_field_writes 覆盖启动捕获关闭。
- 上述单测不独立证明 GameTime、协议和全部业务输出一致。修改生命周期、最终值读取或适配方案时，
  仍需按迁移标准进行 native batch、Node 事件与状态、JS 业务结果的内容对照。
- 声称性能改善或删除过滤补丁时，使用同输入、同配置、串行的性能对照；计时不能替代内容验证。
- 只维护本文档时检查源码时序、链接与 diff，不重复运行解析或 benchmark。

## 源码定位

以下为仓库相对路径；函数名用于后续定位，避免行号变化造成误读。

| 位置 | 核对点 |
| --- | --- |
| source2-demo/src/parser/demo/svc.rs | entity_created / entity_updated / entity_deleted / read_entity_fields |
| source2-demo/src/stream/reader/field.rs | read_fields_with：逐次捕获后写入状态 |
| 下游 core_rust/src/parser.rs | capture_entity_field_updates / on_entity_create / emit_entity_field_updates / start_parse_dem_bytes_with_options |
| 下游 core_rust/src/entity_output.rs | capture_entity_field_updates / take_updated_entity_fields / entity_fields_patch_payload / remove_cached_entity |
