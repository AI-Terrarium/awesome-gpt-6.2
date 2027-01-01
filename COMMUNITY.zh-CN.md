# 社区作品集

[← Awesome GPT-6.2](README.zh-CN.md) · [English](COMMUNITY.md) · **简体中文**

第一节收录 OpenAI 11 月 17 日正式发布后分享的作品，后续各节也包括发布前的案例。模型标注沿用作者的说法。凡是作者根据线索推测实际模型的条目，都标明路由不确定。标为录屏的链接可以看作品效果，在线链接可以打开原作。作者称为模拟的作品，在此按视觉演示收录。

[发布后案例](#发布后案例) · [Oneshot Visuals](#oneshot-visuals) · [插画、动画与设计](#插画动画与设计) · [可交互作品](#可交互作品) · [3D 世界](#3d-世界与程序化场景) · [动态与模拟](#视觉模拟与动态效果) · [游戏与对比](#玩法与动画对照)

## 发布后案例

| 作品 | 模型 | 作者分享了什么 |
| --- | --- | --- |
| 恒星诞生 · u/GapNew4766 | Astra 6.2 单独制作，对照 Astra + Qwen 3.8 | 同一份简报做成两段单文件 HTML 短片，可以对照日食、恒星点火和行星轨道场景。[作者原帖](https://www.reddit.com/r/ChatGPTPro/comments/1xyty9y/gpt62_astra_built_the_same_3d_scene_for_162/) |
| Three.js Eval 作品集 · u/k1rd | Sol 6.2 High · 作者报告 | 与其他模型使用同一组固定提示词，可以逐个打开场景。作者称全部场景均可运行，其中一项经过修复；发帖时尚无盲评票数或排名。[作品集](https://threejseval.com/models/gpt-6.2-sol-high) · [作者的配置与结果](https://www.reddit.com/r/OpenAI/comments/1xz037w/gpt62_sol_results_on_a_standard_threejs_eval_16/) |
| Hearth 家庭事务面板 · Amanda Caswell | Astra 6.2 · 作者报告 | 将日历、餐单、购物清单和家务放在同一个面板。[11 月 18 日提示词与截图](https://www.tomsguide.com/ai/chatgpt/i-tested-chatgpts-new-gpt-6-2-astra-with-one-prompt-and-built-a-website-id-actually-use)。作者称改动可保存；文中未提供公开试玩或源码。 |
| 三项视觉编程对照 · u/Fresh-Resolution182 | Astra 6.2 · 作者报告 | 一帖对照了 Three.js 平台跳跃游戏、带油门滑块和实时读数的交互式喷气发动机课程，以及一段 3D 动态作品。作者报告三次运行费用分别为 $0.13、$0.14 和 $0.09；这是作者报告的单次运行成本，不是 API 标准单价。[作者原帖、视频、提示词与运行表](https://www.reddit.com/r/ArtificialInteligence/comments/1y16hqw/gpt62_astra_vs_claude_fable_52_on_3_real_creator/) |
| 代码绘制的咖啡因动画 · u/Fresh-Resolution182 | Astra 6.2 对比 Fable 5.2 · 作者报告 | 定时、可逐帧控制的 HTML 动画，解释咖啡因如何阻断腺苷受体。作者报告 Astra 单次运行成本为 $0.12；这是运行成本，不是 API 标准单价。[作者对照、提示词与录屏](https://www.reddit.com/r/ArtificialInteligence/comments/1y058uq/fable_52_vs_gpt62_astra_wrote_the_same_explainer/) |
| 2.5D 无尽森林游戏 · u/FilipeDM | 混合流程：Astra 6.2 与 GPT Image 2.6 · 作者报告 | Astra 将作者用图像模型生成的精灵图组装成可玩的横向视角游戏。帖子称地图可以一直探索，并注明尚未加入敌人。[作者原帖与录屏](https://www.reddit.com/r/aigamedev/comments/1y0crgm/gpt_image_26_gpt_astra_62/) |
| 100 个 HTML 视觉实验 · MiaAI Lab | Astra 6.2 · 仓库自述 | 可搜索的独立网页作品集，每项附提示词和渲染预览。[公开仓库与作品集](https://github.com/MiaAI-Lab/GPT-6.2-Astra-100-HTML-Files) · [作者制作的缩略图](https://github.com/MiaAI-Lab/GPT-6.2-Astra-100-HTML-Files/tree/main/thumbs) |
| 100 份 Sol HTML 视觉作品 · MiaAI Lab | Sol 6.2 · 仓库标注 | 独立于上方 Astra 作品集的 100 个单文件作品，每项附提示词和预览。包含用可移动 UV 光圈显露虚构花朵纹路的 Night Pollinators。[作品集](https://MiaAI-Lab.github.io/GPT-6.2-Sol-100-HTML-Files/) · [源码与提示词](https://github.com/MiaAI-Lab/GPT-6.2-Sol-100-HTML-Files)。 |
| Limon 动画对照 · Avenox | 混合流程：Astra 6.2 Extra High，分别使用纯代码和 ImageGen · 作者报告 | 11 月 17 日直播中的两段 30 秒无声工坊故事：一段采用 SVG/SMIL，另一段在 Canvas 中编排六张生成图。[制作说明](https://github.com/avenoxai/astra-notlari/tree/main/testler/03-limon-karsilastirmasi) · [SVG 源码](https://github.com/avenoxai/astra-notlari/blob/main/yayin-2026-11-17/09-limon-svg-kod/sonuc/limon.svg)。图像生成版本仅提供截图。 |
| Necrolord 骷髅动画 · u/AC-Daniel | Codex 中的 Astra 6.2 · 作者报告 | 基于现有 Unity 骷髅预制体改进动画，以约 20 个精灵图切片和手工动画为上下文。[作者录屏与讨论](https://www.reddit.com/r/codex/comments/1y3dzx9/i_was_kind_of_disapointed_with_gpt_astra_62_but/)。作者称其他预制体的效果较差；模型归因仅指这次动画改进，不代表整款游戏。 |
| 飞龙袭城：代码与视频模型对照 · u/Fresh-Resolution182 | Astra 6.2 · 作者报告 | Astra 编写了飞龙掠过城镇的单个 Three.js 文件，作者在 Chrome 中逐帧录制，再与使用相同场景和运镜要求的 Seedance 2.5 视频单独对照。[作者对照与录屏](https://www.reddit.com/r/ArtificialInteligence/comments/1y63o7y/can_a_language_model_make_a_better_video_than_a/)。帖中的 Astra 成本为估算值，未附公开代码或可玩版本。 |
| Gary Busey SVG 肖像 · BuseyBench | Sol 6.2 · 站点报告 | 11 月 17 日禁用联网的生成记录，提供矢量肖像的渲染预览和 SVG 下载，可对照 Astra 的同题输出。[Sol 记录、提示词与 SVG](https://www.buseybench.com/runs/run-gpt-6-2-sol-openrouter-1794944837949-i6npp) · [Astra 对照](https://www.buseybench.com/runs/run-gpt-6-2-astra-openrouter-1794944827321-z6qcj)。站点评分来自 AI 评审。 |
| 博物馆恐龙短片 · u/Minute_Razzmatazz914 | 混合流程：Codex 中的 GPT-6.2 Astra 与 GPT Image 2.5 · 作者报告 | 一段 52 秒的 Blender 短片，以博物馆照片为参考。作者称 Astra 编写场景 Python，负责建模、骨架绑定、动画、材质、灯光与镜头；GPT Image 2.5 制作了多角度参考图和片尾 QR 迷宫图案。流程还包括 Resolve/Fusion 后期、本地渲染和授权音效。[作者原帖与短片](https://www.reddit.com/r/TopologyAI/comments/1y5ihd4/i_directed_a_blender_short_with_gpt_astra_62/)。 |
| 海岸通勤 · aufkrawall | Codex 中的 Astra 6.2 x-high · 作者报告 | 按仓库的单文件 HTML 提示词，用 SVG 动画呈现鹈鹕沿海岸骑车。[托管网页](https://aufkrawall.github.io/pelican/gpt62astraxhighcodex.html) · [源码](https://github.com/aufkrawall/pelican/blob/main/gpt62astraxhighcodex.html) · [共同提示词与模型标注](https://github.com/aufkrawall/pelican)。未找到项目复用许可证。 |
| 鹈鹕夜骑 · aufkrawall | Codex 中的 Sol 6.2 x-high · 作者报告 | 同一道鹈鹕骑车 SVG 题目的深青色夜景版本。[托管网页](https://aufkrawall.github.io/pelican/gpt62solxhighcodex.html) · [源码](https://github.com/aufkrawall/pelican/blob/main/gpt62solxhighcodex.html) · [其他模型的输出](https://github.com/aufkrawall/pelican)。各版本分别由不同模型生成，属于独立输出。 |
| 带光照的 SVG 角色 · u/Desperate_Horror | Astra 6.2 · 作者报告 | 11 月 25 日分享的幻想 RPG 角色：用 Python 编写 SVG，在 Godot 中绑定骨架并制作待机、走路、奔跑和死亡动画，再沿 SVG 轮廓生成法线贴图以调整光照。[作者录屏、提示词与工具说明](https://www.reddit.com/r/aigamedev/comments/1y4ktnq/i_asked_for_some_vector_art_i_was_impressed_by/)。未附公开源码或试玩链接。 |
| F-35B 飞行模拟原型 · u/L0rdCha0s | 混合流程：Astra 6.2，后续研究使用 GPT-6 Pro · 作者报告 | Three.js 飞行原型的录屏，后续演示加入座舱和发动机效果。作者注明地形来自 swisstopo，飞机由现有 FlightGear 模型修改而来；Blender 由 Codex 操作。[作者录屏与流程说明](https://www.reddit.com/r/vibecoding/comments/1y5xzhf/had_some_codex_credits_left_over_for_the_day_this/)。帖子尚未提供可核验的公开仓库或试玩链接。 |
| ViaX 安卓浏览器 · Wakab4 | Sol 6.2 · 仓库标注 | Kotlin WebView 浏览器，支持扫码缩放、嵌套网页中的用户脚本、站点数据管理和代理配置。[源码与作者模型标注](https://github.com/Wakab4/ViaX) · [功能和截图](https://github.com/Wakab4/ViaX/blob/main/README.en.md)。提供安卓项目源码，未找到项目复用许可证。 |
| Orlo R1 矢量设计 · u/aintnoplanetx | Sol 6.2 High · 作者报告 | Sol 为一款虚构的便携录音机兼四轨磁带合成器绘制了可编辑的 SVG 产品页。作者给 Sol、Opus 5.5 和 Gemini 4 Neon 发了相同的任务，自述没有手动修改结果。[Sol 画布与回放](https://pimvizo.com/canvas/?c=c0933e3e796e1e22bb39de72b2b28406) · [作者提示词、录屏与对照](https://www.reddit.com/r/OpenAI/comments/1yimbzo/blind_design_test_gpt62_sol_vs_opus_55_vs_gemini/) |
| 仓鼠卧推 · KostiKoNeuro | Astra 6.2 · 作者报告 | 仓鼠蹬着腿，眼镜往下滑，终于把一颗葵花籽举过头顶。SVG 动画每 7.6 秒循环一次。[动画与提示词](https://kostikoneuro.github.io/astra-6-2-solo/1-svg/?lang=en) · [SVG 源码](https://github.com/KostiKoNeuro/astra-6-2-solo/tree/main/1-svg) |
| 章鱼钢琴家 · KostiKoNeuro | Sol 6.2 · 作者报告 | 七条腕足弹琴，剩下一条踩延音踏板。整段 SVG 动画每八秒循环一次。[动画与提示词](https://kostikoneuro.github.io/gpt-6-2-sol-solo/1-svg/?lang=en) · [SVG 源码](https://github.com/KostiKoNeuro/gpt-6-2-sol-solo/tree/main/1-svg) |
| Amber Sound · DarthJML | Astra 6.2 · 作者报告 | 一艘红帆船在晨光中穿过挪威峡湾。Astra 用 Canvas 2D 绘制了这段动画。[在线演示](https://darthjml.github.io/viking-fjord-bench/scenes/gpt-6.2-astra.html) · [HTML 源码](https://github.com/DarthJML/viking-fjord-bench/blob/main/scenes/gpt-6.2-astra.html) · [生成记录](https://github.com/DarthJML/viking-fjord-bench) |
| Iron Tide · DarthJML | Sol 6.2 · 作者报告 | 同样是长船穿越峡湾，Sol 用 WebGL 表现船桨划动和水中的山崖倒影。[在线演示](https://darthjml.github.io/viking-fjord-bench/scenes/gpt-6.2-sol.html) · [HTML 源码](https://github.com/DarthJML/viking-fjord-bench/blob/main/scenes/gpt-6.2-sol.html) · [生成记录](https://github.com/DarthJML/viking-fjord-bench) |
| Alder Pass · calcutter | Sol 6.2 · 作者报告 | 在这款俯视角 Phaser 游戏里，拿铲子砸开木箱，借着火把的光搜寻补给，撑过五分钟。[试玩](https://calcutter.github.io/opg/sol-6.2/) · [源码](https://github.com/calcutter/opg/tree/main/sol%206.2) · [模型对照](https://github.com/calcutter/opg) |
| 定格动画人偶 · u/Evgeniiyyy | Sol 6.2 High · 作者报告 | 人偶探出头，挥挥手，又眨了眨眼。Sol 参照一张图片在 Blender 中建模，用形态键控制眼睛，用蜡笔工具绘制特效。[录屏与制作过程](https://www.reddit.com/r/codex/comments/1xzr1gr/gpt_62_sol_high_stopmotion_animation_in_blender/) |
| 六项 Blender MCP 实验 | 混合流程 · Hydrogen 写提示词，Astra 6.2 制作 · 作者报告 | 作者测试了阻尼对软泥回弹的影响，还试了给陀飞轮手表上弦，并通过分解视图查看零件。[作者测试记录](https://www.reddit.com/r/OpenAI/comments/1xzlivx/i_tested_gpt_62_astra_on_6_different_3d_builds/) |
| 机甲前线（Мехфронт） · suntehnik | Sol 6.2 · 作者自述 | 用文字指令改装机器人的装甲或武器，核对造价后再交给工厂生产。作者同时公开了初版和根据反馈修改后的版本。[在线体验](https://iron-ai-rts-model-bench.web.app/games/gpt-sol-codex/index.html) · [两版源码](https://github.com/suntehnik/iron-ai-rts-model-bench/tree/main/implementations/gpt-sol-codex) |
| Spillway Run · KostiKoNeuro | Astra 6.2 · 作者自述 | 可以趁吊桥放下时一杆过桥，也可以沿水池边绕行。[球场与提示词](https://kostikoneuro.github.io/astra-6-2-solo/4-minigolf/?lang=en) · [源码](https://github.com/KostiKoNeuro/astra-6-2-solo/tree/main/4-minigolf/game) |
| Tideline · KostiKoNeuro | Sol 6.2 · 作者自述 | 沿加速带瞄准，等水闸打开再推杆。打在关闭的闸门上，球会弹回来。[球场与提示词](https://kostikoneuro.github.io/gpt-6-2-sol-solo/4-minigolf/?lang=en) · [源码](https://github.com/KostiKoNeuro/gpt-6-2-sol-solo/tree/main/4-minigolf/game) |
| 任务栏浣熊 Pip · KostiKoNeuro | 混合流程 · Astra 6.2 + GPT Image · 作者自述 | 复制链接时，浣熊会举起望远镜，复制数字时则掏出算盘。九个姿势由 GPT Image 绘制。[作者演示](https://kostikoneuro.github.io/astra-6-2-solo/3-desktop-pet/?lang=en) · [C# 源码](https://github.com/KostiKoNeuro/astra-6-2-solo/tree/main/3-desktop-pet/source) |
| 任务栏狐狸 Pip · KostiKoNeuro | 混合流程 · Sol 6.2 + GPT Image · 作者自述 | 拎起小狐狸，抛向 Windows 桌面，它在半空和落地时会摆出不同的姿势。13 张精灵图由 GPT Image 绘制。[作者演示](https://kostikoneuro.github.io/gpt-6-2-sol-solo/3-desktop-pet/?lang=en) · [C# 源码](https://github.com/KostiKoNeuro/gpt-6-2-sol-solo/tree/main/3-desktop-pet/source) |
| KeyMo · YouWhee | Sol 6.2 · 作者自述 | 把快捷键和鼠标操作画成教程插图。用加号表示同时按下，用箭头表示下一步，再导出 PNG 或 SVG。 [示例](https://github.com/YouWhee/KeyMo) · [单文件源码](https://github.com/YouWhee/KeyMo/blob/main/KeyMo.html) |
| REALMFORGE II — WORLD · shioa2006-game | Astra 6.2 · 作者自述 | 派商队运去工具，换回木材建设城镇。在这款日文策略游戏里，你要靠五地之间的贸易建起一座大桥。 [在线体验](https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game24/index.html) · [源码](https://github.com/shioa2006-game/ONE_PROMPT_WORLDS/tree/main/game24) |
| Nachtlinie (Astra) · lukasjarmara | Astra 6.2 · 作者自述 | 这款订票原型以夜车驶过高架桥的插画开场。下方可以按日期比较从慕尼黑到的里雅斯特的票价。 [在线体验](https://lukasjarmara.github.io/ai-design-comparisons/sites/nachtlinie/r2-astra62/) · [源码](https://github.com/lukasjarmara/ai-design-comparisons/tree/main/sites/nachtlinie/r2-astra62) · [题目与模型](https://github.com/lukasjarmara/ai-design-comparisons) |
| Nachtlinie (Sol) · lukasjarmara | Sol 6.2 · 作者自述 | 在 Sol 的订票原型里沿地图查看路线，挑选铺位，再生成一张模拟乘车凭证。 [在线体验](https://lukasjarmara.github.io/ai-design-comparisons/sites/nachtlinie/r2-sol62/) · [源码](https://github.com/lukasjarmara/ai-design-comparisons/tree/main/sites/nachtlinie/r2-sol62) · [题目与模型](https://github.com/lukasjarmara/ai-design-comparisons) |
| Dice Tower · dilemma017 | Astra 6.2 · 作者自述 | 第三次投掷时，三颗骰子都要掷出六点。对比 Astra 和 Opus 5.5 如何处理落定前的最后一跳。图中 Astra 费用由作者根据不完整的用量记录估算。 [提示词与离线版本](https://github.com/dilemma017/ai-demos/tree/main/demos/dice-tower) |
| 喷气发动机剖视动画 · u/TripZealousideal9158 | Sol 6.2 High · 作者自述 | 这段 15 秒的 Three.js 录屏对比了 Sol 和 Opus 5.5。作者指出，Sol 画出了更细致的压气机，但热成像叠层变成了彩色矩形。 [录屏与生成设置](https://www.reddit.com/r/codex/comments/1xzifyd/codex_cli_gpt62_sol_vs_claude_opus_55_same_prompt/) |
| 竞技场射击游戏对照 · u/malloc_sizeof_char | Astra 6.2 · 作者自述 | 同一条提示词没有指定美术风格。GPT-6 Astra 用了霓虹灯光，GPT-6.2 Astra 把战场放在晴空下的沙色围墙之间。 [分屏录屏](https://www.reddit.com/r/codex/comments/1y15mpk/lowbudget_gaming_gpt6_astra_vs_gpt62_astra/) |
| Kudowa-Zdrój · Bartosz Kotrys | 混合流程 · 作者自述 | 骑车穿过波兰温泉小镇，或驾驶滑翔机飞越国境。Astra 6.2 拼接地图与激光雷达数据，加入自行车物理模型。作者通过语音助手让 Sol 6.2 调度 Codex 会话。 [在线体验](https://kudowa-zdroj.kotrys.dev/?lang=en) · [作者手记](https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/) |
| Templo do Véu · ViktorKav | 混合流程 · 作者自述 | 在地下神殿迎战巨型守卫。Astra 6.2 用 Blender 搭建神殿，Sol 6.2 整合 Tripo 资产并编写游戏代码，Fable 5.2 负责协调和动画收尾。 [在线体验](https://viktorkav.com.br/apoio/templo-do-veu/jogo.html) · [源码与说明](https://github.com/viktorkav/templo-do-veu/blob/main/docs/PROCESSO.md) |
| Midnight Shift · zhenzhenliu-propel | 混合流程 · 作者自述 | 夜游虚构的新宿街区，或与两名对手竞速。作者注明使用了 GPT-6.2 Astra 和 GPT-6.3 Astra，未细分两者的分工。 [在线体验](https://zhenzhenliu-propel.github.io/midnight-shift/) · [源码与说明](https://github.com/zhenzhenliu-propel/midnight-shift) |
| Forma 矢量编辑器 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 拖动节点改变花瓣轮廓，或选中重叠的图形，试试合并、相减和取交集。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=086/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/086/sol/01) |
| Vertex 约束草图 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 给线段设定长度或角度，再拖动顶点，看看草图的其他部分如何随之调整。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=091/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/091/sol/01) |
| Driftline · dmoliveira | Sol 6.2 xhigh · 作者自述 | 用有限的墨水画出一条通往传送门的路线，让宇航员沿线飞行，看看沿途能收集几颗星。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=066/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/066/sol/01) |
| 丛林水潭神庙 · alesha-pro | Astra 6.2 xhigh · 作者自述 | 调整抖动强度，细看这座像素风微缩场景如何表现神庙下的瀑布和碧绿水潭。 [在线体验](https://bench-portal.pages.dev/games/pixel-art-sunken-temple-diorama/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/pixel-art-sunken-temple-diorama) |
| PlayStation VR2 头显重建 · ecliPSVR2 | 混合流程 · 作者自述 | Astra 6.3 负责建模，Astra 6.2 负责后期处理。图册中的尺寸取自数字模型，作者尚未对照实物核验。 [模型、渲染图与图册](https://github.com/ecliPSVR2/3d-model) |
| RetroDesk 95 · Shuryne | Astra 6.2 Max · 作者自述 | 用像素画板画一幅画，存到虚拟磁盘，再从桌面打开。 [在线体验](https://html-toys.shuryne.com/works/win95-os/gpt-6.2-astra-max.html) · [源码](https://github.com/Shuryne/html-toys/blob/main/public/works/win95-os/gpt-6.2-astra-max.html) · [模型出处](https://github.com/Shuryne/html-toys/blob/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/assets/toys.js#L66-L72) |
| 七巧动物园 · Shuryne | Astra 6.2 Max · 作者自述 | 旋转、翻转七块 SVG 拼板，拼出动物剪影，给集章册添一枚印章。 [在线体验](https://html-toys.shuryne.com/works/tangram-menagerie/gpt-6.2-astra-max.html) · [源码](https://github.com/Shuryne/html-toys/blob/main/public/works/tangram-menagerie/gpt-6.2-astra-max.html) · [模型出处](https://github.com/Shuryne/html-toys/blob/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/assets/toys.js#L112-L118) |
| 索芙维尔播放器 · Shuryne | Astra 6.2 Max · 作者自述 | 选一首曲目，调节唱机的动效强度。播放器没有声音，频谱仍会跟着节拍起伏。 [在线体验](https://html-toys.shuryne.com/works/softwell-player/gpt-6.2-astra-max.html) · [源码](https://github.com/Shuryne/html-toys/blob/main/public/works/softwell-player/gpt-6.2-astra-max.html) · [模型出处](https://github.com/Shuryne/html-toys/blob/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/assets/toys.js#L296-L302) |
| Proof Mono / Serif · Dani | 混合流程 · 作者自述 | 切换字体，看看证明中的 “Suppose” 和 “Thus” 如何自动着色。Sol 6.2 实现了这两款 OpenType 字体，并改写了 Claude 起草的演示页。 [在线体验](https://cb341-slop.github.io/proof-font/) · [源码与分工](https://github.com/cb341-slop/proof-font) |
| Guagua Bench · Astra · u/Evening_Zebra4695 | Astra 6.2 · 作者自述 | 查看鹈鹕邮差的 SVG 源码，或观察小球在旋转六边形内的碰撞。每件作品都只生成一次，未作修补。 [在线体验](https://guagua-alvin.top/models/gpt-6-2-astra) · [展页源码](https://github.com/dmf6009/guagua-tools/blob/main/models/gpt-6-2-astra.html) · [作者原帖](https://www.reddit.com/r/SideProject/comments/1yjrd86/i_ran_14_frontier_llms_1shot_on_the_exact_same/) |
| Guagua Bench · Sol · u/Evening_Zebra4695 | Sol 6.2 · 作者自述 | 对照 Canvas 打砖块游戏、SVG 专注计时器和鹈鹕骑车动画。展页可以逐件查看源码。 [在线体验](https://guagua-alvin.top/models/gpt-6-2-sol) · [展页源码](https://github.com/dmf6009/guagua-tools/blob/main/models/gpt-6-2-sol.html) · [作者原帖](https://www.reddit.com/r/SideProject/comments/1yjrd86/i_ran_14_frontier_llms_1shot_on_the_exact_same/) |
| Mall Action · Astra · rlorca | Astra 6.2 xhigh · 作者自述 | 从夕阳下的天台出发，坐电梯下楼，进红门商店寻找藏起来的包裹。 [在线体验](https://rlorca.github.io/mall-action/gpt-6.2-astra-xhigh/) · [源码](https://github.com/rlorca/mall-action/tree/gpt-6-2-astra-xhigh) · [作者对照评测](https://rlorca.github.io/mall-action/) |
| Mall Action · Sol · rlorca | Sol 6.2 xhigh · 作者自述 | 在同题制作的 Sol 版里，按 Shift 调出商场地图，规划收集六个包裹的路线。 [在线体验](https://rlorca.github.io/mall-action/gpt-6.2-sol-xhigh/) · [源码](https://github.com/rlorca/mall-action/tree/gpt-6-2-sol-xhigh) · [作者对照评测](https://rlorca.github.io/mall-action/) |
| Saltwake · chojondocho | Astra 6.2 Max · 作者自述 | 循着失踪妹妹的铃声，潜入被淹没的修道院。作者给每个模型的任务相同，都要用一个 HTML 文件完成游戏。 [在线体验](https://chojondocho.github.io/single-html-game-bench/codex-gpt-6-2-astra-max.html) · [源码](https://github.com/chojondocho/single-html-game-bench/blob/main/codex-gpt-6-2-astra-max.html) · [同题提示词](https://github.com/chojondocho/single-html-game-bench) |
| 高斯泼溅雪山场景 · u/eddietree | Astra 6.2 · 作者自述 | 一个披着红斗篷的人沿雪坡往上走，山脊上矗立着一座深色建筑。作者在评论中说，他让 Astra 用高斯泼溅渲染这个场景。 [录屏与作者说明](https://www.reddit.com/r/aigamedev/comments/1xz49b4/realtime_gaussian_splats/) |
| Droid Inspector · nikitasor980-cloud | Sol 6.2 · 作者自述 | 离线查看传感器读数，测试触控和振动，导出文本报告。作者说明，这些测试只用于初步检查设备。 [安卓源码与说明](https://github.com/nikitasor980-cloud/Droid-Inspector) |
| 虚构案件研读 · wjed | 在 Codex 中指定 Sol 6.2 · 实际模型快照未核实 | 读一份虚构的案情记录，判断顾客为什么砸碎商店橱窗，再把自己的分析与模型当时的回答作比较。 [在线体验](https://wjed.github.io/openai-demo/Demo.html) · [源码](https://github.com/wjed/openai-demo) · [运行记录](https://github.com/wjed/openai-demo/blob/main/app/example/direct-run.json) |
| Strata 材质编辑器 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 连接噪声和颜色节点，在球体、立方体和圆环上对比同一种材质。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=085/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/085/sol/01) |
| Trace 调试器 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 单步进入递归求阶乘的函数，选择一个栈帧，查看这次调用的局部变量。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=093/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/093/sol/01) |
| 物理画板 Tumble · dmoliveira | Sol 6.2 xhigh · 作者自述 | 用销钉把木条固定成跷跷板，让球落在一端。重置后换个支点再试。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=119/sol/02) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/119/sol/02) |
| 织物平铺工具 Weave · dmoliveira | Sol 6.2 xhigh · 作者自述 | 把斜拍的地毯照片与四行四列的平铺图对照，打开辅助线检查接缝。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=355/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/355/sol/01) |
| 森林冒险精灵动画预览 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 逐帧查看小狐狸的跳跃动作，把提取出的姿势和原始精灵图对照。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=343/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/343/sol/01) |
| upper-flow · Blender 手部绑定 · u/FirmAstronaut9858 | Sol 6.2 · 作者自述 | 对比插件更新手部工具前后，四个模型分别怎样让渔妇握住钓竿。最右列是 Sol 的两次渲染。 [前后对照](https://github.com/AnamKwon/upper-flow) · [作者原帖](https://www.reddit.com/r/codex/comments/1yx7quw/i_logged_how_stronger_models_do_visual_work/) |

<a href="https://dmoliveira.github.io/renderfolio/?detail=119/sol/02"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/119/sol/02/preview.jpg" alt="方格画布上的小球、跷跷板和一排多米诺骨牌" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=355/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/355/sol/01/preview.jpg" alt="地毯照片与蓝色连续纹样" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=343/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/343/sol/01/preview.jpg" alt="林中的小狐狸和下方的动画帧序列" width="295"></a>

<a href="https://github.com/AnamKwon/upper-flow"><img src="https://raw.githubusercontent.com/AnamKwon/upper-flow/main/docs/img/hands-before-after.jpg" alt="四组握竿手势对比，最右列为 GPT-6.2 Sol" width="540"></a>

<a href="https://dmoliveira.github.io/renderfolio/?detail=085/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/4cbbdce5c3af53df9cdae4529465afd1b4d2bd66/public/runs/085/sol/01/preview.jpg" alt="材质节点图和带紫色大理石纹的球体" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=093/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/4cbbdce5c3af53df9cdae4529465afd1b4d2bd66/public/runs/093/sol/01/preview.jpg" alt="暂停的阶乘程序、变量和调用栈" width="295"></a>

<a href="https://rlorca.github.io/mall-action/gpt-6.2-astra-xhigh/"><img src="https://raw.githubusercontent.com/rlorca/mall-action/77081c07eefab7f0f04406745b6420c33b46372a/docs/mall.png" alt="夕阳下，特工站在玩具店上方的天台上" width="250"></a>
<a href="https://rlorca.github.io/mall-action/gpt-6.2-sol-xhigh/"><img src="https://raw.githubusercontent.com/rlorca/mall-action/d0f69a40d46479c5030813357c0a25881c49354c/docs/mall.png" alt="特工乘坐两排商店之间的电梯" width="250"></a>

<a href="https://html-toys.shuryne.com/works/win95-os/gpt-6.2-astra-max.html"><img src="https://raw.githubusercontent.com/Shuryne/html-toys/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/covers/win95-os/gpt-6.2-astra-max-576.webp" alt="复古桌面上的开始菜单和系统监视器" width="295"></a>
<a href="https://html-toys.shuryne.com/works/tangram-menagerie/gpt-6.2-astra-max.html"><img src="https://raw.githubusercontent.com/Shuryne/html-toys/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/covers/tangram-menagerie/gpt-6.2-astra-max-576.webp" alt="天鹅剪影和七块彩色拼板" width="295"></a>

<a href="https://html-toys.shuryne.com/works/softwell-player/gpt-6.2-astra-max.html"><img src="https://raw.githubusercontent.com/Shuryne/html-toys/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/covers/softwell-player/gpt-6.2-astra-max-576.webp" alt="黑胶唱片与五首曲目的播放队列" width="295"></a>
<a href="https://cb341-slop.github.io/proof-font/"><img src="https://raw.githubusercontent.com/cb341-slop/proof-font/master/previews/serif-idempotent-preview.png" alt="Proof Serif 给证明中的提示词着色" width="295"></a>

<a href="https://dmoliveira.github.io/renderfolio/?detail=086/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/60a03f2ea503ad87d631a9b28c14403e06e1153a/public/runs/086/sol/01/preview.jpg" alt="矢量编辑器中的笑脸花朵" width="224"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=091/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/60a03f2ea503ad87d631a9b28c14403e06e1153a/public/runs/091/sol/01/preview.jpg" alt="标有尺寸的草图和选中的斜边" width="224"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=066/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/60a03f2ea503ad87d631a9b28c14403e06e1153a/public/runs/066/sol/01/preview.jpg" alt="隔着深谷望向传送门的宇航员" width="224"></a>

<a href="https://bench-portal.pages.dev/games/pixel-art-sunken-temple-diorama/"><img src="https://bench-portal.pages.dev/games/pixel-art-sunken-temple-diorama/cover.webp" alt="丛林中的像素瀑布与石阶" width="224"></a>
<a href="https://github.com/ecliPSVR2/3d-model"><img src="https://raw.githubusercontent.com/ecliPSVR2/3d-model/bdddf71a9a18bfde1305d4829efb705a387a5247/Model/Renders/overview.png" alt="重建的头显模型正面和侧面" width="224"></a>

<a href="https://kudowa-zdroj.kotrys.dev/?lang=en"><img src="https://quesma.com/_astro/kudowa-in-play-poster.CXQd94OF.jpg" alt="游戏中的温泉小镇俯瞰图" width="224"></a>
<a href="https://viktorkav.com.br/apoio/templo-do-veu/jogo.html"><img src="https://viktorkav.com.br/apoio/templo-do-veu/guardiao.webp" alt="剑士迎战神殿守卫" width="224"></a>
<a href="https://zhenzhenliu-propel.github.io/midnight-shift/"><img src="https://raw.githubusercontent.com/zhenzhenliu-propel/midnight-shift/main/media/gameplay.jpg" alt="Midnight Shift 中的跑车与雨夜街道" width="224"></a>

<a href="https://github.com/YouWhee/KeyMo"><img src="https://github.com/user-attachments/assets/b1914746-1b86-4fbe-8c42-5e11cf5f34b6" alt="KeyMo 键鼠操作图编辑器" width="390"></a>
<a href="https://shioa2006-game.github.io/ONE_PROMPT_WORLDS/game24/index.html"><img src="https://raw.githubusercontent.com/shioa2006-game/ONE_PROMPT_WORLDS/77d891d2680e5c8519f89954dde7191ad0092d37/game24/tools/playthrough.webp" alt="Realmforge 的三幅游戏画面" width="140"></a>

<a href="https://lukasjarmara.github.io/ai-design-comparisons/sites/nachtlinie/r2-astra62/"><img src="https://raw.githubusercontent.com/lukasjarmara/ai-design-comparisons/01a804418a3c99a839facf0c137287b33159510f/thumbs/nachtlinie/r2-astra62.webp" alt="Nachtlinie 订票页 · Astra" width="310"></a>
<a href="https://lukasjarmara.github.io/ai-design-comparisons/sites/nachtlinie/r2-sol62/"><img src="https://raw.githubusercontent.com/lukasjarmara/ai-design-comparisons/01a804418a3c99a839facf0c137287b33159510f/thumbs/nachtlinie/r2-sol62.webp" alt="Nachtlinie 订票页 · Sol" width="310"></a>

<a href="https://github.com/dilemma017/ai-demos/tree/main/demos/dice-tower"><img src="https://raw.githubusercontent.com/dilemma017/ai-demos/ec5dc009372548b57803e1cd91d88aefa5051632/demos/dice-tower/preview.jpg" alt="三颗骰子都掷出六点，左为 Opus，右为 Astra" width="295"></a>

<a href="https://iron-ai-rts-model-bench.web.app/games/gpt-sol-codex/index.html"><img src="https://raw.githubusercontent.com/suntehnik/iron-ai-rts-model-bench/5bcd2037227cfc54598e2af085387e031c36fc19/public/previews/gpt-sol-codex.png" alt="《机甲前线》的工厂和机器人设计面板" width="410"></a>

<a href="https://kostikoneuro.github.io/astra-6-2-solo/4-minigolf/?lang=en"><img src="https://kostikoneuro.github.io/astra-6-2-solo/4-minigolf/game/my-hole.svg" alt="Spillway Run 球道图上的定时吊桥" width="320"></a>
<a href="https://kostikoneuro.github.io/gpt-6-2-sol-solo/4-minigolf/?lang=en"><img src="https://kostikoneuro.github.io/gpt-6-2-sol-solo/4-minigolf/game/my-hole.svg" alt="Tideline 球道图上的栈桥与海堤" width="320"></a>

<a href="https://kostikoneuro.github.io/astra-6-2-solo/3-desktop-pet/?lang=en"><img src="https://kostikoneuro.github.io/astra-6-2-solo/media/t3.jpg" alt="浣熊 Pip 的图鉴和剪贴板反应" width="320"></a>
<a href="https://kostikoneuro.github.io/gpt-6-2-sol-solo/3-desktop-pet/?lang=en"><img src="https://kostikoneuro.github.io/gpt-6-2-sol-solo/media/t3.jpg" alt="Windows 桌面上的狐狸 Pip" width="320"></a>

<a href="https://calcutter.github.io/opg/sol-6.2/"><img src="https://raw.githubusercontent.com/calcutter/opg/7c2e11d8dad6fc050f7ea036d1c3ce8cac212f52/sol%206.2/opg.png" alt="夜色中的 Alder Pass 村庄、火把和日出倒计时" width="400"></a>

<a href="https://kostikoneuro.github.io/astra-6-2-solo/1-svg/?lang=en"><img src="https://kostikoneuro.github.io/astra-6-2-solo/media/t1.jpg" alt="戴眼镜的仓鼠举起一颗条纹葵花籽" width="270"></a>
<a href="https://kostikoneuro.github.io/gpt-6-2-sol-solo/1-svg/?lang=en"><img src="https://kostikoneuro.github.io/gpt-6-2-sol-solo/media/t1.jpg" alt="一只微笑的章鱼在弹紫色三角钢琴" width="270"></a>

<a href="https://github.com/Wakab4/ViaX"><img src="https://raw.githubusercontent.com/Wakab4/ViaX/8da14b7d8bdefe39f07dd0d0be1810c4a2d1d4d4/docs/images/settings-categories.png" alt="ViaX 作者提供的设置截图，含脚本、代理、隐私和数据分类" width="180"></a>

<a href="https://MiaAI-Lab.github.io/GPT-6.2-Sol-100-HTML-Files/"><img src="https://raw.githubusercontent.com/MiaAI-Lab/GPT-6.2-Sol-100-HTML-Files/5fc32da5b8700fe6e575657d4c37dd7359bd7218/thumbs/004-night-pollinators.jpg" alt="Night Pollinators：可移动光圈显露虚构花朵的 UV 纹路" width="480"></a>

<a href="https://www.tomsguide.com/ai/chatgpt/i-tested-chatgpts-new-gpt-6-2-astra-with-one-prompt-and-built-a-website-id-actually-use"><img src="https://cdn.mos.cms.futurecdn.net/uZ7a46fApaQChpifaFz9k7.jpg" alt="Amanda Caswell 实测中的 Hearth 家庭事务面板" width="480"></a>

<a href="https://github.com/avenoxai/astra-notlari/tree/main/testler/03-limon-karsilastirmasi"><img src="https://raw.githubusercontent.com/avenoxai/astra-notlari/main/yayin-2026-11-17/09-limon-svg-kod/sonuc/kare-22sn.jpg" alt="作者录屏中 Limon SVG 动画第 22 秒的画面" width="480"></a>

<a href="https://www.reddit.com/r/TopologyAI/comments/1y5ihd4/i_directed_a_blender_short_with_gpt_astra_62/"><img src="https://external-preview.redd.it/i-directed-a-blender-short-with-gpt-astra-6-2-v0-MDF5amd2b25udN?auto=webp&amp;crop=smart&amp;format=pjpg&amp;s=288bab1de7e3f5aafba85076761d4038a02772f7&amp;width=640" alt="作者海报：博物馆展厅中显现的恐龙骨架" width="480"></a>

<a href="https://www.buseybench.com/runs/run-gpt-6-2-sol-openrouter-1794944837949-i6npp"><img src="https://khrpvcypgryhnhkojtze.supabase.co/storage/v1/object/public/artifacts-public/runs/run-gpt-6-2-sol-openrouter-1794944837949-i6npp/artifact-run-gpt-6-2-sol-openrouter-1794944837949-i6npp-thumb.png?v=87d9589f26" alt="BuseyBench 的 Sol SVG 肖像渲染预览：金发、蓝眼睛与露齿笑容" width="240"></a>

## Oneshot Visuals

JamesTsetsekas 在 Codex 中让 Astra 6.2 和 Sol 6.2 各做同样的六道题，推理强度都设为 High。每张卡片都附有对应的运行记录和源码。[作者说明](https://github.com/JamesTsetsekas/oneshot-visuals)介绍了 11 月 19 日开始的这组测试和预览图的截取方法。

<table>
<tr>
<td width="50%" valign="top"><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P1-astra62"><img src="https://raw.githubusercontent.com/JamesTsetsekas/oneshot-visuals/eeb2121be6751b647ec59ad84f1d96c032844f39/captures/VIS-P1-astra62/2026-11-19T08-37-58-732Z-69292/poster.png" alt="暮色温室 · Astra" width="300"></a><br><b>暮色温室</b><br><sub>JamesTsetsekas · Astra 6.2 High · 作者自述</sub><br>越过柑橘树，看灯光怎样映在池塘里。<br><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P1-astra62">作品与题目</a> · <a href="https://github.com/JamesTsetsekas/oneshot-visuals/tree/main/builds/VIS-P1/astra62">源码</a></td>
<td width="50%" valign="top"><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P1-sol62"><img src="https://raw.githubusercontent.com/JamesTsetsekas/oneshot-visuals/eeb2121be6751b647ec59ad84f1d96c032844f39/captures/VIS-P1-sol62/2026-11-19T08-38-24-516Z-69292/poster.png" alt="暮色温室 · Sol" width="300"></a><br><b>暮色温室</b><br><sub>JamesTsetsekas · Sol 6.2 High · 作者自述</sub><br>沿着睡莲池边的地砖看枝叶投下的影子。<br><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P1-sol62">作品与题目</a> · <a href="https://github.com/JamesTsetsekas/oneshot-visuals/tree/main/builds/VIS-P1/sol62">源码</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P2-astra62"><img src="https://raw.githubusercontent.com/JamesTsetsekas/oneshot-visuals/eeb2121be6751b647ec59ad84f1d96c032844f39/captures/VIS-P2-astra62/2026-11-19T08-20-04-783Z-49544/poster.png" alt="Kestrel 手压泵 · Astra" width="300"></a><br><b>Kestrel 手压泵</b><br><sub>JamesTsetsekas · Astra 6.2 High · 作者自述</sub><br>把爆炸图里的零件和活塞剖面一一对上。<br><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P2-astra62">作品与题目</a> · <a href="https://github.com/JamesTsetsekas/oneshot-visuals/tree/main/builds/VIS-P2/astra62">源码</a></td>
<td width="50%" valign="top"><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P2-sol62"><img src="https://raw.githubusercontent.com/JamesTsetsekas/oneshot-visuals/eeb2121be6751b647ec59ad84f1d96c032844f39/captures/VIS-P2-sol62/2026-11-19T08-38-25-630Z-69292/poster.png" alt="Kestrel 手压泵 · Sol" width="300"></a><br><b>Kestrel 手压泵</b><br><sub>JamesTsetsekas · Sol 6.2 High · 作者自述</sub><br>对照手柄上抬和下压时两个阀门的位置。<br><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P2-sol62">作品与题目</a> · <a href="https://github.com/JamesTsetsekas/oneshot-visuals/tree/main/builds/VIS-P2/sol62">源码</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P3-astra62"><img src="https://raw.githubusercontent.com/JamesTsetsekas/oneshot-visuals/eeb2121be6751b647ec59ad84f1d96c032844f39/captures/VIS-P3-astra62/2026-11-19T08-20-07-682Z-49544/poster.png" alt="直线连杆机构 · Astra" width="300"></a><br><b>直线连杆机构</b><br><sub>JamesTsetsekas · Astra 6.2 High · 作者自述</sub><br>曲柄来回摆动，带着滑块沿两条导轨往复运动。<br><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P3-astra62">作品与题目</a> · <a href="https://github.com/JamesTsetsekas/oneshot-visuals/tree/main/builds/VIS-P3/astra62">源码</a></td>
<td width="50%" valign="top"><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P3-sol62"><img src="https://raw.githubusercontent.com/JamesTsetsekas/oneshot-visuals/eeb2121be6751b647ec59ad84f1d96c032844f39/captures/VIS-P3-sol62/2026-11-19T08-38-26-242Z-69292/poster.png" alt="直线连杆机构 · Sol" width="300"></a><br><b>直线连杆机构</b><br><sub>JamesTsetsekas · Sol 6.2 High · 作者自述</sub><br>以网格为参照，看长臂末端怎样走出一条直线。<br><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P3-sol62">作品与题目</a> · <a href="https://github.com/JamesTsetsekas/oneshot-visuals/tree/main/builds/VIS-P3/sol62">源码</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P4-astra62"><img src="https://raw.githubusercontent.com/JamesTsetsekas/oneshot-visuals/eeb2121be6751b647ec59ad84f1d96c032844f39/captures/VIS-P4-astra62/2026-11-19T08-38-03-971Z-69292/frame-6.png" alt="末班渡轮 · Astra" width="300"></a><br><b>末班渡轮</b><br><sub>JamesTsetsekas · Astra 6.2 High · 作者自述</sub><br>跳板放下时，码头的灯亮了，水面也多了一道倒影。<br><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P4-astra62">作品与题目</a> · <a href="https://github.com/JamesTsetsekas/oneshot-visuals/tree/main/builds/VIS-P4/astra62">源码</a></td>
<td width="50%" valign="top"><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P4-sol62"><img src="https://raw.githubusercontent.com/JamesTsetsekas/oneshot-visuals/eeb2121be6751b647ec59ad84f1d96c032844f39/captures/VIS-P4-sol62/2026-11-19T08-38-36-103Z-69292/frame-6.png" alt="末班渡轮 · Sol" width="300"></a><br><b>末班渡轮</b><br><sub>JamesTsetsekas · Sol 6.2 High · 作者自述</sub><br>唯一的乘客走上码头，渡轮随即倒退着驶回海湾。<br><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P4-sol62">作品与题目</a> · <a href="https://github.com/JamesTsetsekas/oneshot-visuals/tree/main/builds/VIS-P4/sol62">源码</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P5-astra62"><img src="https://raw.githubusercontent.com/JamesTsetsekas/oneshot-visuals/eeb2121be6751b647ec59ad84f1d96c032844f39/captures/VIS-P5-astra62/2026-11-19T08-19-31-667Z-57240/poster.png" alt="晴夜统计表 · Astra" width="300"></a><br><b>晴夜统计表</b><br><sub>JamesTsetsekas · Astra 6.2 High · 作者自述</sub><br>选中两个单元格，就能比较不同月份或观测点的晴夜数。八个观测点用的都是模拟数据。<br><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P5-astra62">作品与题目</a> · <a href="https://github.com/JamesTsetsekas/oneshot-visuals/tree/main/builds/VIS-P5/astra62">源码</a></td>
<td width="50%" valign="top"><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P5-sol62"><img src="https://raw.githubusercontent.com/JamesTsetsekas/oneshot-visuals/eeb2121be6751b647ec59ad84f1d96c032844f39/captures/VIS-P5-sol62/2026-11-19T06-50-06-047Z-67712/poster.png" alt="晴夜统计表 · Sol" width="300"></a><br><b>晴夜统计表</b><br><sub>JamesTsetsekas · Sol 6.2 High · 作者自述</sub><br>切换到偏差视图，再按夜空亮度筛选同一组模拟数据。<br><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P5-sol62">作品与题目</a> · <a href="https://github.com/JamesTsetsekas/oneshot-visuals/tree/main/builds/VIS-P5/sol62">源码</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P6-astra62"><img src="https://raw.githubusercontent.com/JamesTsetsekas/oneshot-visuals/eeb2121be6751b647ec59ad84f1d96c032844f39/captures/VIS-P6-astra62/2026-11-19T08-20-37-323Z-49544/poster.png" alt="耦合摆 · Astra" width="300"></a><br><b>耦合摆</b><br><sub>JamesTsetsekas · Astra 6.2 High · 作者自述</sub><br>拉开 25 个摆中的一个再松手。调节阻尼，观察波能传多远。<br><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P6-astra62">作品与题目</a> · <a href="https://github.com/JamesTsetsekas/oneshot-visuals/tree/main/builds/VIS-P6/astra62">源码</a></td>
<td width="50%" valign="top"><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P6-sol62"><img src="https://raw.githubusercontent.com/JamesTsetsekas/oneshot-visuals/eeb2121be6751b647ec59ad84f1d96c032844f39/captures/VIS-P6-sol62/2026-11-19T08-20-40-778Z-49544/poster.png" alt="耦合摆 · Sol" width="300"></a><br><b>耦合摆</b><br><sub>JamesTsetsekas · Sol 6.2 High · 作者自述</sub><br>在自由端和固定端之间切换，看波怎样沿着摆列反射回来。<br><a href="https://jamestsetsekas.github.io/oneshot-visuals/#/run/VIS-P6-sol62">作品与题目</a> · <a href="https://github.com/JamesTsetsekas/oneshot-visuals/tree/main/builds/VIS-P6/sol62">源码</a></td>
</tr>
</table>

## 插画、动画与设计

以下作品在正式发布前分享，模型标签和对照说明来自作者。

| 作品 | 模型 | 可以看什么 |
| --- | --- | --- |
| 月下像素小镇 · @SahilPanhotra | Sol | 樱花、灯火和水面倒影。作者称动画用代码绘制。[录屏](https://x.com/SahilPanhotra/status/2119461852426219747) |
| 骑 BMX 的狮子 · @SahilPanhotra | Sol | 狮子一边骑车一边抛接，背景走过四季。[录屏](https://x.com/SahilPanhotra/status/2119458278115835912) |
| 两幅代码肖像 · @marcthecreatorr | Sol | 作者称两幅肖像由 SVG 绘制，原帖提供提示词和成图。[原帖](https://x.com/marcthecreatorr/status/2119466616693850352) |
| 一笔一笔画肖像 · @Ananth7e | Sol | 看模型实时画出 Sam Altman 的肖像。[录屏](https://x.com/Ananth7e/status/2119482362614677566) |
| 单文件网页设计挑战 · @Stargridcompass | Sol 对比 Opus 5.5 | 同一提示词，让两个模型各做一张让人想截图分享的网页。[对照](https://x.com/Stargridcompass/status/2119743048364277820) |
| 模型发布动画 · @GulaGala001 | Astra | 作者制作的 GPT-6.2 Astra 发布概念动画。[录屏](https://x.com/GulaGala001/status/2116921245296132479) |
| 像素幻想小镇 · @notjazii | Astra 对比 GPT-6 Astra | 同一提示词分别在 Codex 和 Devin 运行，两个结果的工具环境也不同。[对照](https://x.com/notjazii/status/2117323835364245744) |

## 可交互作品

| 作品 | 可以体验什么 | 模型说明与链接 |
| --- | --- | --- |
| 雪中邮局 · @nelia | 探索雪中的车站、切换视角并打开一封信。 | Astra，模型路由不确定。作者表示，使用记录中没有显示新版本。[在线 HTML](https://yukino-snowletter-halt.atonelia.chatgpt.site/) · [创作者帖子与提示词](https://linux.do/t/topic/3117060#post_10) |
| 童年地毯赛车 · @noclipepe | 驾驶迷你赛车，在游戏地毯上驰骋。 | 混合使用。创作者称赛车逻辑和对手 AI 使用 Sol，画面、物理效果与集成使用 Fable 5.2。[在线体验](https://noclipepe.pages.dev/rug/) · [创作者帖子](https://x.com/noclipepe/status/2120107337650155798) |
| 逆潮电台 · Thweki | 中文像素横版游戏，设有修理铺和调频教程。 | 上传者称为 Astra 测试产物，未提供生成对话。[源码与移植说明](https://github.com/Thweki/undertow-fm) · [桌面浏览器预览](https://page.thweki.com:8443/undertow-fm/)。网页版含后续兼容性改动；上传者的检查未完成教程。未找到游戏自身代码或美术的复用许可。 |

<a href="https://github.com/Thweki/undertow-fm"><img src="https://raw.githubusercontent.com/Thweki/undertow-fm/main/docs/browser-review/gameplay-movement.png" alt="逆潮电台的修理铺与未完成的教程" width="480"></a>

## 3D 世界与程序化场景

[Meridian Sound Racing](README.zh-CN.md#3d--astra-62) 是 OpenAI 标注由 Astra 6.2 制作的城市竞速游戏，可选择赛车和赛制。

[Fini 的《近日点》和《苍岚之境》](README.zh-CN.md#3d--astra-62) 附作者公开的提示词、源码和托管入口；《近日点》的 [Sol 版本](README.zh-CN.md#3d--sol-62) 可按同题对照。模型标签均为作者报告的发布前测试，路由未核实。

3D 作品预览已放进首页，按 [Astra 6.2](README.zh-CN.md#3d--astra-62) 和 [Sol 6.2](README.zh-CN.md#3d--sol-62) 浏览。

## 视觉模拟与动态效果

| 作品 | 看点 | 作者报告的模型与来源 |
| --- | --- | --- |
| 动态测试 · @BreezeOg1 | 与节拍同步的转场、镜头运动和故障特效。工作流程使用了参考视频、角色素材和音频。 | [Sol](https://x.com/BreezeOg1/status/2119495488445497489) |
| 只有四种工作？· @yuchenz79260729 | 一段代码生成的短片，使用 Swift 渲染、Python 生成配乐，并在本地生成语音。 | [Sol，模型路由不确定](https://x.com/yuchenz79260729/status/2122391206386925698) |
| Fieldwork · CmdBench | 在 Canvas 2D 绘制的高山空地上，调节篝火的风力和燃料。页面附有各项操作的说明。 | Astra 6.2 Max · 作者报告。[在线体验与运行记录](https://cmdbench.com/one-prompt/fire-smoke/gpt-6.2-astra-max/) |
| Emberfield · CmdBench | 用同样的控件照看月光下的篝火，也可以暂停并逐步观察烟雾的变化。 | Sol 6.2 Max · 作者报告。[在线体验与运行记录](https://cmdbench.com/one-prompt/fire-smoke/gpt-6.2-sol-max/) |

CmdBench 于 12 月 1 日用同一提示词分别运行两个 GPT-6.2 模型，各一次。按 Codex CLI 记录的 token 用量和 API 标价估算，Astra 这次运行约 3.99 美元，Sol 约 1.22 美元。[共同提示词与运行数据](https://cmdbench.com/one-prompt/fire-smoke/#build-measurements)

<a href="https://cmdbench.com/one-prompt/fire-smoke/gpt-6.2-astra-max/"><img src="https://cmdbench.com/one-prompt/fire-smoke/gpt-6.2-astra-max-480.webp" alt="Fieldwork，Astra 绘制的高山空地篝火" width="300"></a>
<a href="https://cmdbench.com/one-prompt/fire-smoke/gpt-6.2-sol-max/"><img src="https://cmdbench.com/one-prompt/fire-smoke/gpt-6.2-sol-max-480.webp" alt="Emberfield，Sol 绘制的满月、湖泊和石圈篝火" width="300"></a>

## 玩法与动画对照

| 作品 | 录屏展示内容 | 作者报告的模型与原帖 |
| --- | --- | --- |
| 游戏地毯赛车效果对比 · @noclipepe | 使用相同地毯和提示词，比较赛车机制与画面效果。这是前期测试，对上方的混合模型游戏有所启发。 | [Sol 与 Fable 5.5，路由为作者报告](https://x.com/noclipepe/status/2119728047754547326) |
| 代码动画效果对比 · @vikktorrrre | 创作者对同一条提示词生成的两种结果进行比较。 | [Sol 与 Opus 5.5，路由为作者报告](https://x.com/vikktorrrre/status/2119473712751649201) |

## 其他资源

- [Bench Portal 的 Astra 6.2 xhigh 作品](https://bench-portal.pages.dev/?model=GPT-6.2-Astra%20xhigh)里还有动画短片、着色器实验和交互实验室。各作品目录中的 [game.json 文件](https://github.com/alesha-pro/bench-portal/tree/main/games)标明了所用模型。
- [OpenAI 游戏展示](https://developers.openai.com/showcase/games) 和 [OpenAI 网站展示](https://developers.openai.com/showcase/websites) 收录了多个模型世代的作品。请在各项目页面查看具体使用的模型。
- SandBase 的 [Astra 列表](https://github.com/sandbase-lab/awesome-gpt-6-2-astra) 与 [Sol 列表](https://github.com/sandbase-lab/awesome-gpt-6-2-sol) 汇集了创作者录屏，其中许多视频录制自生成的 HTML 页面。
- @cheercheung 的 [Astra 示例](https://github.com/cheercheung/awesome-gpt-6-2-astra-guide-and-use-cases) 与 [Sol 示例](https://github.com/cheercheung/awesome-gpt-6-2-sol-use-cases) 便于追溯社交媒体帖子、录屏和任务说明。
- 这些发现列表中的模型标签有时与创作者帖子的说法不一致。例如，[Mallow Catch 的创作者](https://x.com/RenaRoze_doll/status/2118310499213312478) 将作品归功于 Opus 5.5，尽管同一帖子也提到了 GPT-6.2。帖子中提及某个模型，并不一定代表作品就是用它制作的。
