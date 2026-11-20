# 脚本

<p align="center"><a href="Scripting.en.md">English</a> · <a href="Scripting.md">中文</a></p>

KubeJS 负责表达「什么时候播放、影响多少、目标在哪里」，不需要用 JS 重新实现蒙皮。Java 每个 tick 推进动画、IK、物理、蒙皮与渲染一次，脚本回调在姿态求值之前执行一次，不会在骨骼、顶点、物理子步或渲染循环里运行。

## 两种入口

| 入口 | API / 运行方式 | 是否自动分享 |
| --- | --- | --- |
| `kubejs/client_scripts/*.js` | KubeJS 全局 `RigWorks.register(id, callback)`，本地角色每 tick 回调 | 不上传整个全局脚本目录 |
| `kubejs/rigworks/<avatar>/` | `manifest.json` + `mappings.json` + `controller.js`，受限独立 Rhino 环境，按玩家隔离 | 按分享开关与服务器协议发布 |

两种环境的 API 不相同。全局 `frame.model()` 这类示例不能原样复制进专用动作包；可分享包使用经过验证的 `api.command(...)` 命令形式。

## 最小原版基线

```javascript
RigWorks.register('pack:player', function (frame) {
  frame.defaultAnimation()
})
```

放进 `kubejs/client_scripts/`，执行 `/kubejs reload client_scripts`。在角色设置里选 **Scripted** 或执行 `/assimploader character mode scripted`，并启用已校准的角色。注册成功会选中该控制器，但不会悄悄启用玩家换模。

`defaultAnimation()` 保留完整原版姿态，包括原版物品动作；`defaultMotion()`（别名 `locomotion()`）保留移动与头部基线，让脚本接管上半身物品动作。两者不是同义词，同一 tick 不要都调用。`CLIPS` 模式不执行这个全局控制器。

## 全局控制器 API

`RigWorks` 提供 `register(id, callback)`、`unregister(id)`、`clear()`、`controllers()`、`use(id)`、`useDefault()`、`active()`、`failure()`、`enable(boolean)`、`profile(resource)`、`reload()`、`status()`。`mode()` / `mode('vanilla'|'scripted'|'clips')` 与 `physicsEnabled()` / `physicsEnabled(boolean)` 暴露与 GUI 和命令相同的独立选项。

注册与选择、profile 与启用设置允许在 Forge 的模组加载线程顶层客户端脚本加载时调用。角色句柄与 frame 控制需要客户端线程。

### frame

| 调用 | 含义 |
| --- | --- |
| `frame.input()` | 本 tick 的玩家状态快照（只读 Map） |
| `frame.state()` | 当前角色/模型会话的脚本状态 |
| `frame.bone('right_hand')` | 从人体映射取得模型真实节点名 |
| `frame.clip('walk')` | 从 profile 取得意图对应的状态或片段名 |
| `frame.model()` | 当前动画实例的播放、混合与 processor 控制接口 |
| `frame.profile()`、`frame.mappings` | profile 与映射数据 |

`frame` 只在本次回调有效，不要存起来延迟使用。`state()` 属于当前绑定，用来记初始化、动作 ID、上次输入与阶段，不需要自己每帧创建状态机。它在控制器替换、模型重载或世界/玩家替换时清空。

### 输入字段

常用字段：`onGround`、`speed`、`sprinting`、`crouching`、`swimming`、`elytra`、`usingItem`、`swingActive`、`swingGeneration`、`swingProgress`、`mainItem`、`offItem`、`primaryArm`、`climbDirection`、`airPhase`、`frozen`、`riptide`。完整集合以仓库 `CharacterActionFrame` 的快照实现为准。

Java Map 用 `.get('field')` 读取，比较数值前用 `Number(...)`，判断字符串用 `String(...)`。不要依赖 Java Map 的属性语法或 Java 装箱真值。

### 姿态、片段与 solver

| 控制 | 前提与边界 |
| --- | --- |
| `frame.ikChains()`、`ik(name, enabled)`、`ikTarget(name,x,y,z)`、`ikStatus(name)` | 角色 solver JSON 先定义命名链；目标为模型空间 |
| `model.processorDefinition(...)` + `processorTarget(...)` | 脚本自有 CCD 链；按真实骨架创建一次 |
| `frame.contacts()`、`contact(id, mainHand)`、`contactWeight(w)`、`noContact()` | 装备定义有 grips 规则且启用接触策略，见[手部接触](Hand-Contacts.md) |
| `frame.morphs()`、`morph(name,weight)` | solver 定义中已存在命名 Morph |
| `frame.motions()`、`motion(name,loop)`、`seekMotion(seconds)`、`pauseMotion(bool)` | 已安装 solver motion 定义，见[动画系统](Animation.md) |
| `frame.physics()`、`physicsBodies()`、`body(id)`、`impulse(...)`、`torqueImpulse(...)` | 已有 physics 定义与运行中的视觉物理服务 |
| `frame.ragdoll(bool)`、`automaticRagdoll()` | 临时视觉布娃娃覆盖与恢复自动策略 |

`model.pose(id, options)` 接受 `bones`（节点到 `{position, rotation, scale, weight}`）、`space`（`local` 或 `model`）、`stage`（`pre_ik` 或 `post_physics`）、`additive` 与 `weight`。旋转是相对绑定/静止姿态的欧拉 XYZ 角度。`space:'model'` 会通过皮肤参考姿态转换解剖模型轴，包括导入骨骼 roll。平移使用导入节点的本地单位，不要假设每根骨骼都用米。

最多 64 个脚本层/姿态 ID，每个姿态 256 根骨骼。缺少片段、骨骼或 solver 定义时脚本无法凭空创造它们。

`ikTarget` 与 `processorTarget` 不接收屏幕坐标。挂点、角色根变换、导入单位与模型朝向都会影响世界→模型坐标转换。握武器应优先校准装备 socket/grip，再用接触 IK 修正副手，避免两个系统持续争抢同一条手臂。

## 专用动作包

作者目录：

```text
kubejs/rigworks/<avatar>/
  manifest.json
  mappings.json
  controller.js
```

```json
{
  "version": 1,
  "id": "example:avatar",
  "profile": "example:models/avatar/profile.json",
  "controller": "example:avatar",
  "scripts": ["controller.js"],
  "mappings": "mappings.json"
}
```

包里只有 JSON/JS 源文件，不含 FBX、贴图、声音或原生库；这些资源必须已经存在于每个客户端。`AvatarPackageRepository.forGame(gameDirectory)` 扫描该目录，`refresh()` 扫描所有作者包，`reload(id)` 只替换指定角色。无效重载报错并保留上一个已发布包。下载缓存目录不参与作者发现。

每个本地/远程 owner 拥有独立的解释器、全局对象、回调与状态；会话重置不影响其他人。命令是数据，在 Java 侧校验后才改动引擎，任意方法调用不会被转发。

### 沙箱预算

隔离环境使用 Rhino 的解释器模式，禁用 Java 反射、Java 对象包装、`eval`、全局 `Function` 构造器、正则与类加载器，并封闭原生构造器与原型。

单次回调限制：32 个源文件、每文件 64 KiB、源包 512 KiB、帧输入 64 KiB、128 条命令、合计输出 32 KiB、JSON 状态 16 KiB、100,000 条解释器指令，以及 50 ms owner 线程 CPU 看门狗（另有 5 秒墙钟看门狗）。在支持分配计数的平台上还有 32 MiB 分配额度。

这是进程内受限解释器，不是操作系统进程沙箱，也不是硬性 JVM 内存配额。单次原生操作在返回后检查，截止期限不是硬实时的 GPU/帧预算。缺少 Rhino 时会退回原生会话，不会提前加载可选依赖类。

## 重载

修改全局 JS 用 `/kubejs reload client_scripts`。固定开发版本通过 Mixin 把标准 CLIENT 重载路径包成事务：注册、选择、注销与清空在加载线程写入空的暂存注册表，成功后原子发布并递增一次 revision；失败则保留已发布的回调、选中项与会话状态。

Mixin 插件只对已检查的 KubeJS 版本生效，且不含 KubeJS 类引用，所以没装 KubeJS 的整合包不会解析可选目标。其他 KubeJS 版本需要重新验证入口与日志方法。

修改 FBX/材质用 `F3+T`，等待异步重新导入，旧句柄不再可用。修改 processor JSON 在资源重载后显式 `reloadProcessor`，或重建角色绑定。

## Demo

可运行示例见仓库 `examples/kubejs/` 与 `examples/rigworks/avatar_behavior/`，不会被自动安装进现有整合包。建议一次只安装一个主控制器，避免「最后注册者被选中」覆盖预期。
