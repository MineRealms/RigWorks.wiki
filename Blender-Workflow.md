# Blender 工作流

<p align="center"><a href="Blender-Workflow.en.md">English</a> · <a href="Blender-Workflow.md">中文</a></p>

模型提供可变形的身体，动画提供姿态，RigWorks 根据玩家状态选择和组合姿态，AssimpLoader 负责底层求值与渲染。一个 FBX 不需要自带全部 Minecraft 动作才能成为可活动的玩家模型。

## 内置样例

`model-tests/block_player/block_player.blend` 的 `BlockPlayer_CharacterEngine` 场景包含 23 根骨骼、624 个顶点、312 个三角形、混合蒙皮权重、Blink/Smile 形态键与四条 PBR 贴图通道，另有 15 条 NLA 轨道覆盖待机、走、跑、蹲、跳、下落、游泳、飞行、鞘翅、骑乘、睡眠、死亡、使用物品与挥击。这些是紧凑的验证动画，不是成品动作。

场景里被静音的 IK 约束演示的是 Blender 侧的制作 setup。FBX/GLB 不保留完整的实时约束语义：把约束烘焙进动作，记录的是计算后的变换，不是 IK 求解器。运行时 IK 由 JSON 侧车描述。

## 重新导出

在 Blender 的 Python 控制台执行：

```python
from pathlib import Path
import bpy
p = Path(bpy.path.abspath("//")).resolve().parent / "scripts/export_block_player.py"
exec(compile(p.read_text(), str(p), "exec"), {"__file__": str(p)})
```

只验证不导出时，在执行字典里加 `"ASSIMPLOADER_EXPORT": False`。脚本会检查权重、混合顶点、动作名、身高与地面，并恢复选择、活动动作、NLA 静音与场景。

## 运行时资源

路径都在 `assets/rigworks/models/character/block_player/` 下（模组或资源包内）。

| 资源 | 职责 |
| --- | --- |
| `profile.json` | 模型、缩放/偏航、人体角色、动作映射、头部朝向、侧车引用 |
| `block_player.fbx` / `.glb` | 几何、蒙皮、导入动作、顶点 Morph 与 PBR 材质 |
| `block_player.instance.json` | AssimpLoader 状态、插值、脚底贴地与 Spring Bone |
| `rig.json` | 骨骼追加、约束 IK、骨骼/组 Morph 与显式 Morph 默认值 |
| `equipment.json` | 物理左右手挂点、米制偏移与原版持物朝向 |
| `physics.json` | 身体形状、骨骼反馈模式、碰撞掩码、关节、弹簧与步长预算 |

资源包通过 Minecraft 正常资源查找覆盖这些资产。本地文件系统路径不会被接受为角色 profile。未知版本字段与无法解析的骨骼会报错。

## 单位与朝向

- 网格与模型坐标使用米。按单位缩放 1 制作，脚底在 `Y=0`。
- `physics.json` 的偏移、形状尺寸、关节位置与线性限制都用米。`BOX` 的尺寸是半长；`CAPSULE` 用半径与沿 Y 的圆柱高度。角度是弧度，四元数是 XYZW。
- `profile.scale` 会一致地缩放几何、偏移与反馈；profile 偏航把作者前方对齐到玩家视觉前方。
- 导入 FBX 可能保留 100 倍的骨骼缩放，物理适配层会在施加米制偏移前剥离它，并在反馈时恢复渲染缩放。Spring Bone 的尾部使用导入节点的本地单位。

## 启用与检查

世界内执行 `/assimploader character enable`，然后切到第三人称。默认 profile 是内置的 block player。

```text
/assimploader character
/assimploader character menu
/assimploader character profile rigworks:models/character/block_player/profile.json
/assimploader character reload
/assimploader character morph Expression 1
/assimploader character ragdoll on
/assimploader character ragdoll auto
/assimploader character motion play solver_probe false
/assimploader character motion pause
/assimploader character motion seek 1
/assimploader character motion resume
/assimploader character motion stop
/assimploader character disable
```

profile、启用开关与性能选择保存在客户端 TOML 的 `[character]` 下。物理可以独立关闭。

## 不支持的语义

PMX/VMD 解析、SDEF/QDEF、UV/材质/翻转/冲量 Morph 语义，以及任意跨骨架重定向，都不由这套 Blender 工作流自动获得。支持的路径是 LBS 蒙皮、导入顶点 Morph 与骨骼/组合 Morph、导入骨骼动画，以及基础 PBR 输入。

进一步阅读：[骨架校准](Rig-Calibration.md)、[动画系统](Animation.md)、[原版动作](Vanilla-Actions.md)。
