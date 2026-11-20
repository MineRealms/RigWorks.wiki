# 原版动作

<p align="center"><a href="Vanilla-Actions.en.md">English</a> · <a href="Vanilla-Actions.md">中文</a></p>

RigWorks 读取真实玩家状态并调用原版 `PlayerModel` 的姿态采样。Minecraft 保留移动、碰撞、物品使用与伤害权限，这些策略只改变渲染出来的角色。

## 三种模式

默认是 `VANILLA`。三者是不同入口，并不总是同时运行。

| 模式 | 行为 | 需要提供什么 |
| --- | --- | --- |
| `VANILLA` | 采样 Minecraft 原版玩家姿态，再重定向到自定义骨架 | 已蒙皮模型、正确的人体映射与必要的轴向校准 |
| `CLIPS` | 按真实玩家状态选择导入片段，组合上半身动作，缺少特殊片段时回退原版姿态 | 模型中的真实片段与动作映射；人体映射仍用于回退与持物 |
| `SCRIPTED` | 执行选中的本地 KubeJS 控制器或角色专用动作包，由它决定动作组合 | 控制器，以及它使用的片段、映射与 solver 数据 |

用 `/assimploader character mode vanilla|clips|scripted` 切换，或在角色设置里选择。选择模式不会替你制作动画：`CLIPS` 不会执行全局 KubeJS 玩家控制器；有效的 `SCRIPTED` 控制器也要自己请求原版基线或明确提供替代动作。脚本缺失或执行失败时，集成路径会尝试回退原版姿态。

## 状态观测

`MinecraftPlayerInputSampler` 每个游戏 tick 采样一次 `AbstractClientPlayer`。本地与远程玩家都使用观测到的运动，不读跳跃键。

空中阶段分为 `grounded`、`takeoff`、`rising`、`apex`、`falling`、`landing`。只有真实的接触→腾空转换才算起跳，悬崖下落不算。落地有三 tick 的观测窗口，被新的起跳打断。分段式原生腿部层有自己的接触迟滞，避免连续移动跳跃时出现一帧绷直腿。

已接入的状态：

| 类型 | 状态 |
| --- | --- |
| 地面移动 | 待机、行走、冲刺、侧移、倒退、蹲伏、蹲行 |
| 腾空与特殊移动 | 跳跃、下落、创造飞行、鞘翅、爬梯、激流 |
| 水与低矮姿态 | 游泳、水中停留、陆地爬行、熔岩状态 |
| 实体状态 | 骑乘、睡觉、受伤、冰冻、死亡 |
| 手部动作 | 物理左右手持物、挥击、吃喝与原版物品使用姿态 |

多关节骨架还会加入有限的肘膝动作（腾空弯膝、爬梯、进食）。它们是视觉近似，不改变玩家重力、骨骼长度或服务器碰撞箱。

## CLIPS 兼容策略

生产路径调用 `controller.updateCompatible(input)`，把返回的 `VanillaPoseSelection` 交给绑定的原生驱动。旧的 `update(input)` 保留为单一主片段 API，供自己负责完整动作组合的集成使用。

兼容路径让移动片段继续播放，同时把使用物品、挥击与可选受伤片段放进 `character:upper-action` 层。遮罩包含已映射的躯干/手臂子树，并显式排除髋部与腿。被接受的挥击会与 Minecraft 的挥击代次和阶段同步。

缺少某个片段时的处理：

- 缺少跑步、倒退或侧移片段时可以用走路片段。
- 缺少下蹲、游泳、鞘翅、死亡等特殊姿态时请求原生骨架，避免站着播待机。
- 没有自定义物品动作片段时保留原版手臂动作与持物姿态。
- `land` 是可选的落地片段，没有就继续普通移动选择。

额外可映射的动作意图包括 `crawl`、`crawl_idle`、`ladder_up`、`ladder_down`、`ladder_idle`、`water_idle`、`lava`、`riptide`、`frozen`、`hurt` 与 `land`。

## 原生细节

采样器会调用原版的手臂姿态选择、模型准备、模型设置与实体旋转，所以持物、使用物品、游泳、鞘翅等状态沿用原版处理。分段式骨架额外加入有限的肘膝动作。

`VanillaPlayerPoseDriver.renderOffset(player)` 复现了被取消的玩家渲染器省略的原版床偏移，需要在世界坐标中、自定义模型偏航与缩放之前应用。

任意手部接触、手指握持、座位接触与脚底贴地仍然依赖校准过的模型映射与 solver 定义。原版姿态回退不能凭空制造模型专属的动作。

## 相关实现

`MinecraftPlayerInputSampler`、`VanillaPlayerPoseDriver`、`VanillaPoseRetargeter`、`PlayerAnimationController`，都在仓库 `src/main/java/cn/minerealms/rigworks/character/` 下。
