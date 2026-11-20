# 骨架校准

<p align="center"><a href="Rig-Calibration.en.md">English</a> · <a href="Rig-Calibration.md">中文</a></p>

骨骼名称正确不等于已经校准。FBX 的 A Pose 不是 Minecraft 的自然下垂中立姿态，高跟鞋的脚轴也不能直接套平底鞋参数。

## 人体映射

`profile.json` 的 `humanoid` 表把语义角色对应到模型真实节点名：

```json
{
  "humanoid": {
    "hips": "Hips",
    "spine": "Spine",
    "chest": "Chest",
    "neck": "Neck",
    "head": "Head",
    "right_upper_arm": "UpperArm.R",
    "right_forearm": "Forearm.R",
    "right_hand": "Hand.R",
    "right_thigh": "Thigh.R",
    "right_shin": "Shin.R",
    "right_foot": "Foot.R"
  }
}
```

左侧是语义角色，右侧换成你模型里的真实名称。工作台面板使用同一套角色名。缺少手部角色时，对应的物理手挂点会被省略。

## 轴向修正

每条人体绑定可以写成一个对象，带 `node`、`referenceRotation` 与 `nativeRotation`：

```json
{
  "right_upper_arm": {
    "node": "MyArm.R",
    "referenceRotation": [0, 0, 0, 1],
    "nativeRotation": [0, 0, 0, 1]
  }
}
```

两者都是归一化 XYZW 四元数，默认单位四元数。`referenceRotation` 保留原有的旋转轴修正含义；`nativeRotation` 在构造原版姿态候选时后乘到导入的 bind-local 旋转上，保留本地平移与有符号缩放，不修改源节点、蒙皮绑定偏移、导入片段或未选中的通道。

校准方法：

- 上臂与前臂先对齐到原生中立方向，再处理手腕/手掌。
- 大腿与小腿同样处理。
- 保留预期的鞋/鞋底朝向，高跟鞋的脚骨不必指向水平。
- 每条肢体都要对照实际的导入绑定数据测量，不要从别的骨架复制四元数。
- 头部朝向要用 `headLook.forward` 从实际 skin bind 姿态反算到模型脸部方向。

控制器以 `SkinBindPose.locals` 为参考；节点树保存的姿态与 inverse bind 姿态可能不同。

## root 与 body 分支

`humanoid.hips` 用于测量身体比例。有些骨架把脊柱和骨盆放在同一个控制节点下的兄弟分支，这时要把共同祖先单独映射：

```json
{
  "humanoid": {
    "root": "All",
    "body": "All",
    "hips": "Hips",
    "spine": "Spine1",
    "chest": "Spine2"
  }
}
```

- `root` 接收整个角色渲染器的旋转，包括游泳与鞘翅俯仰。
- `body` 锚定原生躯干的平移与弯曲。
- 两者都可选，缺省时回退到 `hips`，兼容现有以骨盆为根的骨架。
- 选择能覆盖目标分支的祖先。把 `hips` 映射到公共控制节点会失去用于身体比例的解剖参考。
- `root` 与 `body` 可以是同一个节点，不会重复应用 body 混合。

## 验证边界

单元测试覆盖严格 profile 解析、候选级校准、绑定数据保留、禁用原生时的片段行为，以及校准后的手跟随根旋转、接触权重生命周期与分段膝盖层级。外部 FBX 校准工具用数值方式核对肢体方向。

需要说明的是：床/载具接触、游泳、鞘翅、睡眠、死亡与模型专属的手指握持仍需单独的视觉检查。相关离线工具见仓库 `tools/avatar-validation/`。
