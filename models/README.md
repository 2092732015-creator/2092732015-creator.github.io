# 本地人体资源

当前已接入本地 `Walking.fbx` 和 `Smoking.fbx` 的真实骨骼动画。两份文件均只有 65 骨骼及动作、没有人体 Mesh，因此渲染仍使用低面数人体占位体块，但动作已来自上传的 FBX，不再用程序摆动代替。Walking 约 1.2 秒、Smoking 约 18.2 秒；每人独立克隆骨骼和 AnimationMixer。移动时用 Walking，停留抽烟时用 Smoking；FBX 加载失败时才回退原程序占位动画。以下旧说明中“FBX 尚未绑定”的描述以本段为准。

代码：`src/agents/fbxAvatar.ts` 创建附着于骨骼的人体体块，`FBXHuman.tsx` 加载并混合两段动作；配置 `src/agents/config.ts` 的 `motionUrls` 可调整动作路径。动作文件应保持当前一致的 Mixamo 骨骼命名，横向根位移由程序移除。

当前 `Walking.fbx` 经 FBXLoader 检查包含 65 个骨骼、1 段约 1.2 秒动画（`mixamo.com`），没有 Mesh 或顶点，不能单独渲染成人体。它未被删除，也未被当成可显示人物使用。

当前程序使用标记为 HUMAN PLACEHOLDER 的关节式低面数人体，约 1.75m 高。行走是程序关节动画，不是该 FBX 的骨骼动画。

正式替换：将含人体蒙皮网格及动画的 `human.glb` 放到本目录；模型采用 Y-up、面朝 +Z、行走动画原地循环（去掉根位移）。优先使用一个 GLB 文件内嵌网格、纹理及 Idle/Walking 两段动画。

修改 `src/agents/config.ts`：

```ts
modelUrl: '/models/human.glb',
animations: { idle: 'Idle', walking: 'Walking' },
```

动画名称需与文件实际 clip 名称一致。模型自动按包围盒缩放为指定高度并将脚底对齐原点。每个人物使用独立 SkeletonUtils 克隆和 AnimationMixer，几何及两类人物扫描材质共享；模型加载失败会回退占位人体。缺少某段动画时保留静态姿态，不会伪造骨骼动画。

目前关闭在线 Draco/Meshopt 解码器；请导出未压缩 GLB。若用 GLTF，连同引用的 bin/纹理放在本目录，使用本地相对路径。`Walking.fbx` 后续可在 Blender 等工具中重定向到匹配的正式人体并导出为 GLB 内的 Walking clip。
