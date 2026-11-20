# 工作台与排查

<p align="center"><a href="Workbench.en.md">English</a> · <a href="Workbench.md">中文</a></p>

## 统一工作台

`/lookdev` 或按 `L` 打开 AssimpLoader 的共享工作区。顶部第一行选择模组分区：

- **RigWorks** 提供 Characters 页面：角色选择、Import avatar、分享开关。
- **AssimpLoader** 提供 Models、Edit、Debug。Edit 是共享的预览视口与 Inspector，Edit 里会出现 `[RigWorks]` 标记的 Rig、Actions、Equipment、Behavior 面板。

已初始化的角色在工作台里带 `[RigWorks]` 标记，不再切换到另一套 Rig Editor。普通模型项目不显示角色装备控制。

## 面板职责

| 面板 | 内容 |
| --- | --- |
| Characters | 资源包 profile 与已保存本地 profile 的合并列表，角色选择、导入、上传与显示开关 |
| Rig | 人体骨骼映射、轴向修正、动作意图到片段的映射 |
| Actions | 动作层、时间设置、头部朝向、动作模式 |
| Equipment | 左右手挂点、握持规则、Calibrate held items 入口 |
| Behavior | 专用动作包与 Reload avatar sources |

## 命令

```text
/assimploader character
/assimploader character menu
/assimploader character mode vanilla|clips|scripted
/assimploader character profile <资源 ID>
/assimploader character enable / disable
/assimploader character reload
/assimploader character contacts on|off
/assimploader character physics on|off
/assimploader character ragdoll on|auto|off
/assimploader character morph <名称> <权重>
/assimploader character motion play|pause|resume|stop|seek <秒>
/assimploader character equipment
```

profile、启用开关与性能选择保存在客户端 TOML 的 `[character]` 下。物理可以独立于模式关闭。

## 持久化

工作台项目、角色配置与装备覆盖分别保存：

| 内容 | 位置 |
| --- | --- |
| 工作台项目 | `config/assimploader/workbench/<模型名-哈希-后缀>/` |
| 角色配置 | `config/rigworks/characters/<profile ID 的 SHA-256>.json` |
| 角色 ID 列表 | `config/rigworks/profiles.json` |
| 模型映射 | `config/rigworks/assets.json` |
| 装备覆盖 | `config/rigworks/equipment/<profile namespace>/<profile path>.json` |
| 客户端选项 | `rigworks-client.toml` |

`Apply` 更新当前配置，`Save` 持久化并可再次打开，`Export` 打包成可再次导入的 ZIP。工作台编辑的是配置层，不写回源 FBX。

`rigworks-client.toml` 的游戏内修改通过 `RigWorksConfig.update(...)` 提交完整配置事务：先复制校验当前有效配置，再写临时文件替换正式文件，最后刷新配置缓存。修改上传开关或动画模式不会丢失已选择的模型、接触设置与其他选项。

## 推荐制作顺序

1. 在 3D 软件里检查骨架、蒙皮、绑定姿态、单位与前方，先确保模型本身能正确变形。
2. 导入工作台，确认尺寸、脚底高度、材质与模型朝向。
3. 配置人体映射与必要的轴校准，用 `VANILLA` 先看行走、蹲伏、移动跳跃、游泳与持物。
4. 保存并重新打开，确认读到的是保存后的配置，再处理左右手装备挂点。
5. 在 3D 软件制作少量高质量动作，导出并核对实际片段名，用 `CLIPS` 或脚本混合逐项替换。
6. 需要特殊控制时才使用 `SCRIPTED`，保留完整动作基线并明确各层影响的骨骼。
7. 最后增加手部接触、接地 IK、头发或衣摆物理，并观察性能。
8. 需要多人分享时，把动作整理成专用包，检查接收端资产一致性与实际显示结果。

每一步都建立在前一步已经正确的基础上。遇到手臂翻转时，可以先判断是骨轴校准问题，而不是同时排查动画、脚本、IK 与物理。

## 常见问题

| 现象 | 优先检查 |
| --- | --- |
| 只有待机，对输入没反应 | 模式是否正确；CLIPS 是否有对应片段；脚本是否调用基线；是否正在用预览播放器而不是角色控制器 |
| 编辑后变大了，但原有动作没了 | 是否保存/应用了完整角色项目；是否切换了 profile、模式或脚本来源 |
| 手臂反折，A Pose 下不来 | 人体节点、绑定姿态、`nativeRotation` / `referenceRotation`；先关闭额外 IK 与物理 |
| 连续移动跳跃时腿突然绷直 | 是否使用真实 `onGround` / `airPhase`；是否有旧脚本按按键强行覆盖腾空姿态 |
| 攻击时腿停住 | 是否把全身攻击直接当主片段；上半身遮罩是否包含了髋或腿 |
| 动画一直从头抖动 | 是否每 tick 重播片段、重新创建层或重新编译 processor |
| 脚底滑动 | 动画步幅、移动速度与 `timing` 是否匹配；是否混入未处理的根骨位移 |
| 武器绑在小臂或朝向不对 | 装备挂点节点、左右手独立变换与物品自身 display transform |
| IK 拉飞或够不到目标 | 骨链层级、模型空间目标、单位、目标距离与弯曲限制 |
| 别人看不到动作 | 是否只装了本地全局脚本；服务器是否支持、分享是否启用、专用包是否发布、接收资产是否匹配 |
| 材质或运动拖影 | 当前 Oculus / 光影渲染路径；不要先假定是骨骼或 Z-fighting |
| 离线检查通过但游戏里不对 | 资产是否匹配、profile 是否保存、是否等待异步导入完成（至少 10 秒）再下结论 |

## 验证标签

报告实机状态时使用：

- `TESTED_OFFLINE` — 工具或 Java 测试实际通过
- `TESTED_LIVE` — 指定客户端的输入与视觉步骤实际通过
- `UNVERIFIED_LIVE` — 尚未实机
- `BLOCKED` — 有明确错误与日志证据

没有启动客户端的报告不能写「玩家动作闭环完成」。

## 参考

- [快速开始](Getting-Started.md)
- [角色包](Avatar-Packages.md)
- [多人同步](Multiplayer-Sync.md)
- [脚本](Scripting.md)
