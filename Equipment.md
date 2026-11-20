# 装备

<p align="center"><a href="Equipment.en.md">English</a> · <a href="Equipment.md">中文</a></p>

## equipment.json

可选的 `equipmentDefinition` 角色 profile 资源选择物理左右手挂点。没有它时，挂点默认使用 profile 的 `right_hand` 与 `left_hand` 人体绑定及其参考旋转。

```json
{
  "version": 1,
  "enabled": true,
  "right_hand": {
    "node": "Hand.R",
    "position": [0, 0.055, -0.125],
    "rotation": [0, 0.70710678, -0.70710678, 0],
    "scale": 1
  },
  "left_hand": null
}
```

- `position` 是沿已摆姿态骨骼刚性轴的米制偏移，施加前会移除导入 FBX 的骨骼缩放。
- `rotation` 是归一化本地四元数 `[x,y,z,w]`；`scale` 控制显示的原版物品尺寸。
- 角色 profile 的 scale 仍作用于整个角色及其装备。
- `right_hand` / `left_hand` 是物理手。玩家的惯用手设置决定哪个物理挂点接收主手物品，副手用另一个。
- `enabled:false` 关闭装备；省略或为 null 的挂点关闭该物理手。
- 渲染器收到的是角色网格所用的同一份不可变插值 `PoseSnapshot`，不会读取后续模拟姿态、推进时间或修改背包。

这条路径只替换本地第三人称的世界持物层。盔甲、披风、鞘翅几何、第一人称手臂、背包预览与逐物品的自定义握持姿态是独立的工作。服务器背包、实体尺寸、碰撞、触及距离与伤害权限不变。

## 命名 sockets 与规则

version-1 的 `right_hand`、`left_hand` 与 `grips` 定义继续有效。命名 `sockets` 与有序 `overrides` 是可选的，第一条匹配的规则生效。手臂名称始终指物理左右，与主手选择无关。

```json
{
  "version": 1,
  "right_hand": {"node": "Hand.R"},
  "left_hand": {"node": "Hand.L"},
  "sockets": {
    "spyglass": {"node": "Head", "position": [0, 0, 0.08]},
    "back": {"node": "Chest", "position": [0, 0.2, 0]}
  },
  "overrides": [
    {"arm": "right", "items": ["minecraft:trident"], "states": ["using"],
     "contexts": ["third_person_right_hand"],
     "mount": {"node": "Hand.R", "position": [0, 0, -0.1]}}
  ]
}
```

规则接受 `items`、`tags`、`states`（`held`、`using`、`charged`）、`use_animations` 与 `contexts`。物品与 tag 选择器是二选一，其他非空选择器必须全部匹配。每条规则声明一个命名 `socket` 或内联 `mount`。空选择器接受任意值。偏移单位是米，导入 FBX 的骨骼缩放不会改变物品尺寸。

激活的风镜使用头部帧与原生 `HEAD` 显示上下文，包括原生的侧向偏移与默认俯仰限制。显式声明 `spyglass` socket 时，它已经是最终物品帧，会抑制该默认偏移。

## 世界装备变换工作台

加载并启用自定义角色后按 **Ctrl+H**（可在 Minecraft 控制设置里改键）。其他入口是 `/assimploader character equipment` 与共享 Edit 面板里的 **[RigWorks] Equipment > Calibrate held items**。

工作台直接在游戏世界上编辑，保留世界光照、Oculus PBR 材质与 GPU 姿态缓存。校准期间角色的视觉姿态、显示位置、身体朝向与持物副本都是冻结的，没有第二个预览场景。

| 控制 | 作用 |
| --- | --- |
| Right / Left | 选择物理手，与玩家主手无关 |
| W / 移动工具 | 拖动彩色局部 XYZ 平移箭头 |
| E / 旋转工具 | 拖动局部旋转环 |
| R / 缩放工具 | 拖动物品缩放手柄 |
| Position XYZ | 骨骼帧偏移，单位米 |
| Rotation XYZ | 内在 XYZ 欧拉角，单位度 |
| Scale | 统一物品缩放 |
| 拖动轴标签 | 微调该数值分量，Shift 减小步长 |
| F 或聚焦图标 | 居中并适配实际姿态身体 / 选中的手，保留环绕角 |
| Ctrl+Z / Ctrl+Y | 撤销 / 重做，包括刚才编辑的是哪只手 |
| 重置图标 | 恢复选中手的资源包定义 |
| Save / Ctrl+S | 保存双手挂点 |
| Escape / 关闭图标 | 关闭并丢弃上次保存后的改动 |

金色选择轮廓描绘的是实际烘焙的物品几何；生成的扁平物品使用像素轮廓而不是 alpha 矩形。这是常驻的几何边缘覆盖层，不是光影包的后处理。使用自定义内置渲染器的物品目前保留腕部、 pivot 与 Gizmo，但不接收该轮廓。

周围世界继续运行。这是客户端视觉编辑器：相机不旋转玩家、不移动服务器实体、不改背包。关闭后恢复之前的视角与正常角色显示；编辑期间真实玩家若移动了，角色会回到权威位置。

### 保存位置

覆盖按当前游戏目录本地保存：

```text
config/rigworks/equipment/<profile namespace>/<profile path>.json
```

profile 路径以 `.json` 结尾时不追加后缀。文件内容是装备定义，不是替换角色 profile。JSON 旋转仍是归一化 XYZW 四元数，编辑器显示欧拉度。

删除本地文件并重载角色即可完全回到资源包。要随整合包分发校准，把保存的 JSON 放到角色 profile 的 `equipmentDefinition` 所引用的资源位置。编辑器从不改写资源包 ZIP 或源 FBX。

偏移作用于该 profile 下所有使用这个手挂点的物品，在角色 profile 的统一模型缩放之前、Minecraft 自己的第三人称物品显示变换之前施加。这个编辑器不改写单个物品的显示 JSON，也不创建手指握持动画。

## 装备视图

RigWorks 复用原版物品渲染与原生命名的玩家 RenderLayer。角色姿态由正常动画更新求值，世界、阴影、装备、第一人称与背包视图观察同一份完成的姿态。

- **第一人称**：只替换 `PlayerRenderer.renderLeftHand` / `renderRightHand`。三角形遮罩接受三个顶点在该上臂子链上至少有一半权重的三角形，复用现有变形顶点缓冲，不重新求值动画，不改服务器碰撞箱。导入的肩到肘参考轴对齐原生 +Y，手臂链长度拟合到原生 12 像素第一人称手臂。缺少手臂映射或遮罩为空时保留原生手臂。
- **远程玩家**：可选的 `rigworks:appearance` 通道下发选中的 profile、模式与飞行状态，以及带版本的完整视觉配置和内容寻址的 JSON/JS 包。服务端分配版本、使用真实发送者 UUID、限速并下发目录。移动、背包、使用/挥击状态与游戏权限仍是原版的。
- **盔甲**：身体盔甲使用胸/脊柱/髋帧与推断的肩、躯干、肢体尺寸。可选的 `head` 与 `back` socket 覆盖推断的附着帧。这是附着适配器，不是布料或盔甲合身求解器：刚性的原版盔甲袖子不会在自定义肘部弯曲。
