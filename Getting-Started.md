# 快速开始

<p align="center"><a href="Getting-Started.en.md">English</a> · <a href="Getting-Started.md">中文</a></p>

## 安装

Forge 1.20.1 用 Java 17，NeoForge 1.21.1 用 Java 21。客户端放入匹配的 RigWorks 与 AssimpLoader JAR，例如 `rigworks-1.20.1-1.0.0-forge.jar` 与 `assimploader-1.20.1-1.0.0-forge.jar`，或 `rigworks-1.21.1-1.0.0-neoforge.jar` 与 `assimploader-1.21.1-1.0.0-neoforge.jar`。

KubeJS / Rhino / Architectury 只用于可选脚本，内建原版动作不要求先写脚本。多人分享需要服务端也安装 RigWorks；接收方要自己准备同一份资产，协议不会下载 FBX 或贴图。

## 导入角色

1. 世界内按 `L` 或执行 `/lookdev` 打开工作区。
2. 进入 `RigWorks > Characters > Import avatar`，在系统原生文件选择框里选中 FBX / GLB 或角色 ZIP，不需要手输路径。
3. AssimpLoader 的普通 **Import** 只创建通用资产，不会把带骨骼的模型自动变成角色。只有 RigWorks 的 Import avatar 会建立角色 profile 与 `[RigWorks]` 编辑能力。

## 校准

角色导入后带 `[RigWorks]` 标记，并解锁 Rig、Actions、Equipment、Behavior 面板。校准在共享的 `AssimpLoader > Edit` 里完成：

- 比例、根变换、朝向
- 人体骨骼映射（哪根是手、哪根是腿）
- 必要的轴向修正
- 动作意图到 FBX 片段的映射

先用 **Vanilla** 模式检查原版动作；已有烘焙片段时设置意图映射，需要脚本策略时改用 **Scripted**。

## 应用与保存

| 动作 | 行为 |
| --- | --- |
| **Apply** | 把当前配置交给本地运行时，不代表服务器接受 |
| **Save** | 持久化项目与完整角色配置并应用，之后可再次打开 |
| **Export** | 输出含资产与专用脚本的完整 ZIP，下次在 Import 里选 ZIP 即可恢复 |

工作台修改的是配置层，不会写回源 FBX。关键帧、骨架和权重仍在建模软件里编辑。

## 装备校准

手持物位置不对时，通过 `[RigWorks] Equipment > Calibrate held items` 或 `Ctrl+H` 进入世界装备变换工作台，左右手分别校准，详见[装备](Equipment.md)。

## 专用脚本目录

新建角色的专用行为源自动放在 `kubejs/rigworks/<avatar>/`，支持子目录。Save / Apply / Export 会先异步读取并校验最新源文件，出错会阻止当前操作并保留上一个有效版本。

旧的全局 KubeJS 控制器继续兼容，但不会自动转换成可分发的专用脚本。

## 从源码构建

```powershell
git clone --recurse-submodules https://github.com/MineRealms/RigWorks.git
cd RigWorks
.\gradlew.bat buildAndCollect --console=plain
.\gradlew.bat :1.21.1-neoforge:runClient -PwithKubeJS --console=plain
```

更多参数与测试入口见仓库 `docs/guides/DEVELOPMENT.md`。
