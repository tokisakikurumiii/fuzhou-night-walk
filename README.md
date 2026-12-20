# 南后街夜游 · Fuzhou Night Walk

**[在线漫游 · Play in browser](https://tokisakikurumiii.github.io/fuzhou-night-walk/)**　建议使用桌面浏览器，点击画面后按 W 出发。

沿着雨后的石板路，穿过南后街牌坊与两侧木铺，走进福州三坊七巷的白墙窄巷。巷尾右转，再向左走。回到起点转身，可以看到街对面的院落。

![南后街入口](Gate.png)

## AI 使用声明

本项目通过 **Codex** 协作开发。根据项目作者提供的版本信息，所用模型为 **OpenAI GPT-6.3**。项目作者提供参考照片、确定漫游路线并提出修改意见。Codex 根据这些要求编写了 Blender 场景生成脚本、WebGL 着色器、漫游交互代码和测试脚本，并协助整理文档与发布项目。

## 开始漫游

下载 [index.html](index.html) 的原始文件，用支持 WebGL 2 和 DecompressionStream 的新版桌面 Chrome 或 Edge 打开。开启图形加速，等待场景加载。所有运行资源都已内嵌，断网也可以使用。

| 按键 | 操作 |
| --- | --- |
| W A S D | 行走与横移 |
| 按住 Shift | 奔跑，松开恢复步行 |
| + / − | 每次调整 0.2 米/秒，步速范围 0.8 至 3 米/秒 |
| 鼠标 | 拖动转向，或单击锁定指针，Esc 解除 |
| O | 显示或隐藏当前位置的信息卡 |
| 1 / 2 / 3 | 自然、明亮、深夜 |
| R | 回到牌坊外 |

![白墙窄巷](Alley.png)

## 编辑

备份网页后搜索 `const settings=`。speed 控制初始步速，run 是奔跑倍数，eye 是视点高度，sensitivity 是鼠标灵敏度，fov 是视野角度，mode 是初始夜景档位。搜索 `const presets=` 调整各档的 exposure。保留压缩数据，保存为 UTF-8 后刷新。

用 Blender 4.3.2 打开 [Fuzhou-Nanhou-Street.blend](Fuzhou-Nanhou-Street.blend)。在大纲视图展开「建筑」「地面」「光照」分别编辑，小键盘 0 查看入口相机，F12 渲染。网页使用独立导出的网格、间接光与阴影数据，修改 Blender 后不会自动同步。木纹、墙体风化、湿地反射和镜头光晕由 WebGL 着色器处理，成像与 Cycles 有差异。

场景依据参考照片创作，街巷尺寸、店名、楹联和院落含艺术加工。网页在着色器中完成高动态范围光照计算，再映射到普通屏幕。
