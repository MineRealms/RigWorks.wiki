# 角色包

<p align="center"><a href="Avatar-Packages.en.md">English</a> · <a href="Avatar-Packages.md">中文</a></p>

RigWorks 导入角色后，在 AssimpLoader 的同一工作台里编辑模型覆盖配置。FBX、网格与贴图仍是源资产；变换、节点、材质、挂点、角色参数与动作脚本作为可独立导入的覆盖数据保存。导出不改写 FBX。

## 副本身份

每个角色副本都有稳定的 UUID，profile 与脚本作者目录按它隔离：

```text
profile: rigworks:avatars/<uuid>/profile.json
scripts: kubejs/rigworks/avatars/<uuid>/
```

副本 UUID 不随脚本内容变化。manifest 的 `version` 是文件格式版本，内容 SHA-256 随脚本或副本身份变化。两个副本可以引用同一个 FBX，但各自保存 profile、变换覆盖与脚本；其中一个副本 Apply 不会改动另一个。

角色配置保存在 `config/rigworks/characters/<profile ID 的 SHA-256>.json`，`config/rigworks/profiles.json` 保存可枚举的 ID，模型 ID 由 `config/rigworks/assets.json` 映射到工作台内的 FBX。远端玩家的下载缓存不加入本地可编辑角色列表。

## 导入 ZIP

导入带 RigWorks 标记的角色 ZIP 时，普通 Import、Open、拖入与 RigWorks 入口都会先问：

- **Create an independent copy** — 分配新的 UUID、profile 与脚本目录，即使包内容完全相同也不共享可编辑配置。
- **Update the archive's existing copy** — 更新原副本。脚本内容一致时复用；不同则继续询问是替换该副本脚本、导入为新副本，还是保留本地脚本。

直接打开已保存的本地项目保留其身份。取消会恢复上一个编辑会话并删除本次新解压的项目目录。裸 FBX 只有通过 RigWorks 的 Import avatar 才会建立角色 profile 与 `[RigWorks]` 编辑能力。

## 导出选项

模型文件与 PBR 贴图是 ZIP 的必需内容，其余数据在导出对话框单独勾选：

| 选项 | 内容 |
| --- | --- |
| Rig and animation setup | 人体骨骼映射、动作到 FBX clip 的映射、Rig solver/IK/morph 等角色设置 |
| Equipment and hand transforms | 左右手挂点、握持规则与装备 IK |
| Character root transform | 角色根节点的位置、旋转与缩放覆盖 |
| Physics and runtime options | 角色物理刚体、关节与运行开关 |
| KubeJS avatar scripts | 该副本的 manifest、映射与所有 JSON/JS 脚本 |

未勾选的可选数据不会进入 ZIP。取消 KubeJS 后会同时从项目元数据与归档目录移除脚本快照，避免旧脚本在重新导入时残留。

`.instance.json` 是 AssimpLoader 随模型资源发现的通用实例 sidecar，不是 RigWorks 的 `equipment.json`。它定义的状态、通用挂点、脚底 IK、弹簧与插值不会被 RigWorks 的手持物挂点替代。

ZIP 格式是 `manifest.json + project.workbench.json + assets/ + extensions/`，不是 Minecraft 资源包，下一次从工作台导入。

## 资源包方式

旧的资源包方式继续支持，角色资源放在 `assets/<命名空间>/models/...`：

```text
pack.mcmeta
assets/example/models/character/avatar/
  profile.json
  model.fbx
  model.instance.json
  equipment.json
  rig.json
  physics.json
  textures/...
```

资源引用使用标准 ID，例如 `example:models/character/avatar/profile.json`。角色选择页从资源管理器发现这些 profile，并与本地导入的角色合并显示。

送进工作台时，AssimpLoader 复制模型依赖并生成 `<模型名>.resources.json`，把原命名空间 ID 映射到项目内文件；RigWorks 通过扩展接口声明 profile、装备、Rig/IK 与物理依赖。导入优先采用这些已制作好的配置，不会重新猜测校准过的骨骼与动作映射。

## 默认角色文件

`src/main/resources/assets/rigworks/models/character/block_player/` 的默认配置：

| 文件 | 作用 | 运行状态 |
| --- | --- | --- |
| `profile.json` | 角色入口：模型资源、人体骨骼、动画映射，以及 Rig、物理与装备定义的资源引用 | 必需，角色选择与加载时读取 |
| `equipment.json` | 左右手挂点与弓、弩等握持/双手 IK 规则 | 活跃，共享配置可覆盖默认值 |
| `physics.json` | 身体刚体、碰撞形状、质量、关节与弹簧 | 活跃，但只在启用角色物理时创建物理修饰器 |
| `rig.json` | 骨骼追加、IK、morph、组合动作与程序化 motion | 活跃；`left_leg_probe` 默认禁用，`solver_probe` 需脚本或调试命令显式播放 |
| `block_player.instance.json` | AssimpLoader 通用实例状态/动画映射、附件、脚底 IK、头发弹簧与渲染插值 | 由 AssimpLoader 按模型资源自动发现 |

这些是模组自带的默认模板，不是每次编辑都会改写的源文件。编辑结果存在工作台项目与 RigWorks 的 visual 覆盖数据中，导出 ZIP 才会把当前勾选的编辑数据与资产打包带走。

## 多人分发

上传与「显示他人角色」由客户端开关控制，服务器还需要安装 RigWorks。服务端按玩家 UUID 保存配置版本并分发角色配置与脚本包，不分发 FBX 或贴图。接收端使用按玩家分隔的校验缓存与运行环境，不把远端脚本放入本地作者目录，也不写入 `client_scripts`。两个玩家即使使用完全相同的模型文件，也有独立的拥有者身份与活动配置。

详见[多人同步](Multiplayer-Sync.md)。
