# 手部接触 IK

<p align="center"><a href="Hand-Contacts.en.md">English</a> · <a href="Hand-Contacts.md">中文</a></p>

AssimpLoader 提供受约束的解析式两骨求解器。RigWorks 每个客户端 tick 选择一个物品接触，从传入姿态读取主手的物品显示帧，然后求解另一条手臂。求解器内不运行 JavaScript，主手也不会被强行移动到够不到的目标上。

## 开启

接触默认关闭。在 LookDev 的 Player 页面开启 **Contacts**，在 `rigworks-client.toml` 里设置 `character.handContacts`，或用客户端命令：

```text
/assimploader character contacts on|off
```

这与动作模式和 RigPhysics 相互独立。`/assimploader character` 会显示最近一次接触错误，以及目标是否被触及距离或弯曲限制裁切。

## 握持规则

profile 的 `equipmentDefinition` 指定 JSON 资源。没有 `grips` 的旧文件保持原行为。一个 grip 可以按物品 ID、物品 tag、物理主手臂与状态选择：

```json
{
  "version": 1,
  "right_hand": {"node": "Hand.R"},
  "left_hand": {"node": "Hand.L"},
  "grips": [{
    "id": "rifle_support",
    "tags": ["my_pack:two_handed"],
    "states": ["held"],
    "primary_arm": "right",
    "socket": [0.15, -0.1, 0.05],
    "pole": [0.25, -0.5, -0.15],
    "min_bend": 2,
    "max_bend": 160,
    "weight": 1,
    "free_support": true
  }]
}
```

要使用你模型实际的挂点偏移与四元数。规则按文件顺序求值，第一条匹配生效。`using`、`charged` 与 `held` 是互斥选项，蓄力规则要放在已蓄力持握规则之前。`primary_arm` 默认 `any`，也可以是 `left` / `right`；Minecraft 的主/副手设置会解析到这个物理手臂。`free_support` 可要求另一只背包手为空。最多接受 32 条规则。

- `socket` 是解析后的第三人称相机变换之后、居中物品模型帧里的腕部接触点。物品模型坐标在 `[0,1]` 时要减去中心 `(0.5,0.5,0.5)`，与 ItemRenderer 的居中步骤一致。它不是世界空间位置。
- `pole` 是骨架绑定模型轴下相对肩膀的向量，跟随躯干当前旋转；右支撑臂会镜像其 X 分量。它控制肘部平面，不假设导入骨骼的本地轴。
- 弯曲限制是角度，0 是直臂，180 被排除。够不到的目标会裁切到允许的段长与弯曲范围。

需要定向的手掌/手指接触时，加上 `rotation`（四元数）、`orientation_weight` 与 `hand_offset`（沿手定向帧的米制偏移）。非零 `hand_offset` 要求完整定向权重，避免目标依赖未知的混合手朝向。整体权重不满时输出会混合回传入姿态，因此部分权重下不承诺精确接触与满权重的弯曲限制。

## 脚本策略

```javascript
RigWorks.register('my_pack:contacts', function (frame) {
  frame.defaultAnimation()
  // JSON 通常会自动选择。脚本也可以显式选择一条规则。
  // frame.contact('rifle_support', true) // true 表示物品在主手
  frame.contactWeight(0.8)
})
```

- `contacts()` 枚举规则 ID。
- `contact(id, mainHand)` 在不应用物品/状态过滤的情况下选择一条规则。
- `contactWeight(0..1)` 改变本 tick 的影响。
- `noContact()` 取消本 tick 的接触。
- `contactStatus()` 报告上一次完成的求解，而不是回调期间推测的结果。

覆盖每个 tick 重置；控制器失败会在原生回退之前恢复自动选择。全局开关与布娃娃状态仍是权威。

## 求值顺序与边界

接触 IK 在运动、片段/姿态覆盖与接地对齐之后运行，在刚体反馈之前。物理之后可能移动动态手；布娃娃激活时接触被禁用。装备与钓鱼线消费者继续读取同一份已完成的视觉快照。服务器碰撞、战斗与背包不变。

内置的 block-player 规则是为该样例姿态与原版物品显示变换校准的可选腕部目标演示，不推断也不保证手掌与武器网格接触。改动物品网格、显示变换或骨骼比例的资源包必须自己编写握持数据。烘焙动画不会自动恢复 FBX 的 IK 与物理 authorship 图。

求值采样的是已完成的 tick 姿态，不证明插值 tick 之间、物理反馈之后或任意武器几何的精确接触。
