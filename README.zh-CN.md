# Awesome GPT-6.2

<sub><a href="README.md">English</a> · 简体中文 · Last Updated 2027-01-01</sub>

[**Terrarium 作品库**](https://github.com/AI-Terrarium/terrarium) · [在线作品](https://terraium.ai/) · [源码档案](https://huggingface.co/datasets/AI-Terrarium/terrarium-open-works)

GPT-6.2 的 3D 作品、同题评测和公开源码。Terrarium 收录更多模型做的作品，也整理创作者公开的提示词与代码。

[**试玩 Forest Walks**](https://forest-walks-at-dusk.openai.chatgpt.site/) · [**看 Sol 录屏**](#3d--sol-62) · [**同题对照**](https://artificialanalysis.ai/3d/explorer) · [**找源码**](#公开源码)

<a href="https://github.com/AI-Terrarium/terrarium"><img src="https://raw.githubusercontent.com/AI-Terrarium/terrarium/main/assets/banner.webp" alt="Terrarium 作品库中的 3D 游戏与交互世界" width="768"></a>

287 条 GPT-6.2 案例（Astra 130 · Sol 136 · 混合 21） · [全部 Astra 3D](#3d--astra-62) · [创意编程](#创意编程) · [科学与工程](#科学与工程) · [社区作品](COMMUNITY.zh-CN.md)

## 模型表现

| 指标 | Astra 6.2 | Sol 6.2 |
| --- | --- | --- |
| AA-3D Elo（Max） | **1,318 ± 31** | **1,259 ± 28** |
| API 输入／输出 | **$8 / $40** | **$2 / $10** |

[Artificial Analysis 于 2026 年 11 月 17 日公布了这组分数](https://artificialanalysis.ai/articles/openai-has-the-2-model-in-the-intelligence-index-with-the-release-of-gpt-6-2-astra-and-gpt-6-2-sol/)。评审在两份匿名的同题作品中投票，表中列出 Elo 分数和 95% 置信区间。API 单价按发布时每百万 token 计。下方的实时排名和实测每题成本来自 AA-3D v2。

[同题试玩](https://artificialanalysis.ai/3d/explorer) · [实时排名](https://artificialanalysis.ai/evaluations/aa-3d#aa-3d-leaderboard) · [实测每题成本](https://artificialanalysis.ai/evaluations/aa-3d#cost) · [API 定价](https://openai.com/index/introducing-gpt-6-2-astra-sol/#pricing-and-availability)

## 3D · Astra 6.2

可以先逛逛 Forest Walks，也可以在 Meridian 的城市赛道上跑一圈。前八件作品附有官方制作笔记。下方的社区作品中，还有一卷可以从郊野一路逛到城里的《清明上河图》。

<table>
<tr>
<td width="50%" valign="top"><a href="https://forest-walks-at-dusk.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/forest-walks/gallery-cover.webp" alt="Forest Walks · Thomas Ricouard" width="228"></a><br><b>Forest Walks</b><br><sub>Thomas Ricouard</sub><br>在三种画风里走同一条森林小径，循声找篝火。<br><a href="https://forest-walks-at-dusk.openai.chatgpt.site/">体验</a> · <a href="https://developers.openai.com/showcase/forest-walks">制作笔记</a></td>
<td width="50%" valign="top"><a href="https://escapement.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/escapement/gallery-cover.webp" alt="Escapement · Eric Provencher" width="228"></a><br><b>Escapement</b><br><sub>Eric Provencher</sub><br>看三颗弹珠触发一连串机械装置。<br><a href="https://escapement.openai.chatgpt.site/">体验</a> · <a href="https://developers.openai.com/showcase/escapement">制作笔记</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://dot-rumble-arcade.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/dot-rumble/gallery-cover.webp" alt="Dot Rumble · Chaow Wu" width="228"></a><br><b>Dot Rumble</b><br><sub>Chaow Wu</sub><br>看参考图上的毛绒角色如何变成有骨骼和动作的格斗角色。<br><a href="https://dot-rumble-arcade.openai.chatgpt.site/">体验</a> · <a href="https://developers.openai.com/showcase/dot-rumble">制作笔记</a></td>
<td width="50%" valign="top"><a href="https://light-and-matter.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/light-and-matter/gallery-cover.webp" alt="Light &amp; Matter · Eric Provencher" width="228"></a><br><b>Light &amp; Matter</b><br><sub>Eric Provencher</sub><br>逛一座光影博物馆，近距离看材质、倒影和特效。<br><a href="https://light-and-matter.openai.chatgpt.site/">体验</a> · <a href="https://developers.openai.com/showcase/light-and-matter">制作笔记</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://paris-atlas-street-explorer.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/paris-atlas/gallery-cover.webp" alt="Paris Atlas · Thomas Ricouard" width="228"></a><br><b>Paris Atlas</b><br><sub>Thomas Ricouard</sub><br>在巴黎步行或开车。街道和建筑按地图数据流式加载，部分地标用了照片。<br><a href="https://paris-atlas-street-explorer.openai.chatgpt.site/">体验</a> · <a href="https://developers.openai.com/showcase/paris-atlas">制作笔记</a></td>
<td width="50%" valign="top"><a href="https://cathedral-walk.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/notre-damn/gallery-cover.webp" alt="Notre Damn · Thomas Ricouard" width="228"></a><br><b>Notre Damn</b><br><sub>Thomas Ricouard</sub><br>走进巴黎圣母院，逛小礼拜堂，切换光照时段。<br><a href="https://cathedral-walk.openai.chatgpt.site/">体验</a> · <a href="https://developers.openai.com/showcase/notre-damn">制作笔记</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://terrarium-glasshouse-studio.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/terrarium-glasshouse-studio/gallery-cover.webp" alt="Terrarium Glasshouse Studio · Katia Gil Guzman" width="228"></a><br><b>Terrarium Glasshouse Studio</b><br><sub>Katia Gil Guzman</sub><br>在玻璃罐里摆放植物、苔藓和枝条，再调光看效果。<br><a href="https://terrarium-glasshouse-studio.openai.chatgpt.site/">体验</a> · <a href="https://developers.openai.com/showcase/terrarium-glasshouse-studio">制作笔记</a></td>
<td width="50%" valign="top"><a href="https://imac-g3-in-motion.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/imac-g3-in-motion/gallery-cover.webp" alt="iMac G3 in Motion · Dominik Kundel" width="228"></a><br><b>iMac G3 in Motion</b><br><sub>Dominik Kundel</sub><br>滚动查看电脑如何装配，并切换外壳颜色。<br><a href="https://imac-g3-in-motion.openai.chatgpt.site/">体验</a> · <a href="https://developers.openai.com/showcase/imac-g3-in-motion">制作笔记</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://finiking.github.io/model-lab/play/ashen-reach/"><img src="https://raw.githubusercontent.com/finiking/model-lab/71e379ca9c4f9c733d1b0b846d41aaf4ff68bbb8/play/ashen-reach/cover.jpg" alt="Ashen Reach · Fini Yang" width="228"></a><br><b>苍岚之境 · Ashen Reach</b><br><sub>Fini Yang · Astra，作者报告的发布前测试</sub><br>第三人称动作 RPG 技术切片，含近战、技能与任务面板。发布前模型路由未核实。<br><a href="https://finiking.github.io/model-lab/play/ashen-reach/">体验</a> · <a href="https://github.com/finiking/model-lab/tree/main/demos/ashen-reach">源码与作者说明</a></td>
<td width="50%" valign="top"><a href="https://rutinelabo.com/gpt-6-2-astra/"><img src="https://rutinelabo.com/blog/wp-content/uploads/2026/11/gpt-6-2-astra-images6.webp" alt="NIGHT PORT 太空港弹珠台 · RutineLabo" width="228"></a><br><b>NIGHT PORT</b><br><sub>RutineLabo · 作者称使用 Astra xhigh</sub><br>11 月 18 日同题测试中的太空港弹珠台。作者指出挡板速度仍有问题；各模型使用的客户端不同。<br><a href="https://rutinelabo.com/gpt-6-2-astra/">录屏、预览与测试记录</a></td>
</tr>
<tr>
<td width="50%" valign="top"><b>Meridian Sound Racing</b><br><sub>OpenAI · 官方标注 Astra 6.2</sub><br>未来城市赛道，可选择赛车，参加短程赛或大奖赛，并用键盘驾驶。<br><a href="https://meridian-futuristic-race.openai.chatgpt.site/">体验</a> · <a href="https://openai.com/index/introducing-gpt-6-2-astra-sol/#computer-use-and-interactive-web-design">官方模型说明与录屏</a></td>
<td width="50%" valign="top"><a href="https://finiking.github.io/model-lab/play/perihelion-astra/"><img src="https://raw.githubusercontent.com/finiking/model-lab/71e379ca9c4f9c733d1b0b846d41aaf4ff68bbb8/play/perihelion-astra/cover.jpg" alt="Perihelion · Astra · Fini Yang" width="228"></a><br><b>近日点 · Perihelion</b><br><sub>Fini Yang · Astra，作者报告的发布前测试</sub><br>鹈鹕骑车冲上竖环，倒挂穿过日食。可拖动时间轴并切换机位；模型路由未核实。<br><a href="https://finiking.github.io/model-lab/play/perihelion-astra/">体验</a> · <a href="https://github.com/finiking/model-lab/tree/main/demos/pelican-perihelion">提示词、源码与模型对照</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://news.sulat.com/2026/11/18/openai-gpt-6-2-astra-sol/"><img src="https://news.sulat.com/wp-content/uploads/2026/11/gpt-6-2-astra-one-shot-last-light-streetball-game.gif" alt="Last Light · 3-on-3 voxel streetball · Sulat" width="228"></a><br><b>Last Light 街球</b><br><sub>JP Caparas / Sulat · Astra 6.2，作者报告</sub><br>黄昏球场上的 3 对 3 体素街球，先得 11 分获胜。此处链接为作者录屏。<br><a href="https://news.sulat.com/2026/11/18/openai-gpt-6-2-astra-sol/">作者录屏与模型说明</a></td>
<td width="50%" valign="top"><a href="https://tests.jazii.dev/tests/gpt-6-2-astra-vesper/"><img src="https://tests.jazii.dev/tests/gpt-6-2-astra-vesper/card-poster.jpg" alt="Vesper：河流穿过黄铜框架中的微缩山地" width="228"></a><br><b>Vesper: The River Engine</b><br><sub>@notjazii · Astra 6.2，作者报告</sub><br>画一条路线，生成 3D 河流地景，再沿河飞行或保存制图作品。<br><a href="https://tests.jazii.dev/tests/gpt-6-2-astra-vesper/">体验</a> · <a href="https://tests.jazii.dev/">作者 11 月 18 日测试与提示词</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gangtao.github.io/qingming-3d/gpt-6-2-astra/"><img src="https://raw.githubusercontent.com/gangtao/qingming-3d/cb072ce9ebbcfa6581d3a55fb269d69a535c49aa/gpt-6-2-astra/preview/bridge.jpg" alt="三维长卷中的虹桥、行人和船只" width="228"></a><br><b>清明上河图</b><br><sub>gangtao · Astra 6.2 · 作者报告</sub><br>从虹桥出发，点击底部的长卷缩略图，沿汴河进城或去郊外。<br><a href="https://gangtao.github.io/qingming-3d/gpt-6-2-astra/">体验</a> · <a href="https://github.com/gangtao/qingming-3d/tree/main/gpt-6-2-astra">源码</a> · <a href="https://github.com/gangtao/qingming-3d">制作记录</a></td>
<td width="50%" valign="top"><a href="https://blenderbench.realityreprojector.com/runs/toon-frame__gpt-6.2-astra-think-xhigh__r1__20261118-120638"><img src="https://blenderbench.realityreprojector.com/api/renders/toon-frame__gpt-6.2-astra-think-xhigh__r1__20261118-120638/hero.png?width=640" alt="机器人抱着包裹飞过屋顶" width="228"></a><br><b>屋顶快递</b><br><sub>BlenderBench · Astra 6.2 xhigh · 作者报告</sub><br>绕着送货机器人旋转视角，看看 Blender 场景如何呈现出夕阳下的二维卡通画面。<br><a href="https://blenderbench.realityreprojector.com/runs/toon-frame__gpt-6.2-astra-think-xhigh__r1__20261118-120638">渲染图与运行记录</a> · <a href="https://www.reddit.com/r/OpenAI/comments/1xzoup6/my_personal_project_blender_bench_gpt_62_astra/">作者原帖</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://somora.ai/experiments/cerebro-build/runs/gpt-6.2-astra-max/index.html"><img src="https://raw.githubusercontent.com/thenaxon/somora-cerebro-build/994f63df1dc426a803b539fef7704e4fa4be9bea/runs/gpt-6.2-astra-max/media/poster.webp" alt="装配完成的 Cerebro 服务器" width="300"></a><br><b>Cerebro 服务器装配</b><br><sub>Somora · Astra 6.2 Max · 作者自述</sub><br>拖动镜头，从不同角度看四块显卡装进机箱。在线版还为装配和首次开机配了合成音效。<br><a href="https://somora.ai/experiments/cerebro-build/runs/gpt-6.2-astra-max/index.html">在线体验</a> · <a href="https://github.com/thenaxon/somora-cerebro-build/tree/main/runs/gpt-6.2-astra-max">源码与提示词</a></td>
<td width="50%" valign="top"><a href="https://kostikoneuro.github.io/astra-6-2-solo/5-hamsters/?lang=en"><img src="https://kostikoneuro.github.io/astra-6-2-solo/media/t5.jpg" alt="向日葵和绿色跑轮旁的仓鼠" width="300"></a><br><b>Sunflower Hollow</b><br><sub>KostiKoNeuro · Astra 6.2 · 作者自述</sub><br>选中一只仓鼠，镜头就会跟着它在笼子里转。资料卡会显示它的父母，以及它是家族中的第几代。<br><a href="https://kostikoneuro.github.io/astra-6-2-solo/5-hamsters/?lang=en">演示与记录</a> · <a href="https://github.com/KostiKoNeuro/astra-6-2-solo/tree/main/5-hamsters/game">源码</a></td>
</tr>
<tr>
<td width="50%" valign="top"><b>Elemental Atlas</b><br><sub>TheOrcDev · Astra 6.2 Ultra · 作者自述</sub><br>炭火上飘起火星，雾气卷成漏斗。还可以对照 Sol 的版本，看两者怎样表现海浪和岩石。<br><a href="https://4elements.dev/?model=astra-6.2-ultra">在线体验</a> · <a href="https://github.com/TheOrcDev/4elements/tree/main/apps/astra-6.2-ultra">源码</a> · <a href="https://github.com/TheOrcDev/4elements">同题对照</a></td>
<td width="50%" valign="top"><a href="https://ryanbowie.github.io/cathedral-benchmarks/builds/gpt-6.2-astra/"><img src="https://raw.githubusercontent.com/RyanBowie/cathedral-benchmarks/9c104b484696b4f0bf91ce32d6ac882ec36bce78/assets/gpt-6.2-astra.jpg" alt="莱茵河畔的教堂双塔与导览标记" width="300"></a><br><b>科隆大教堂导览</b><br><sub>RyanBowie · Astra 6.2 Max · 作者自述</sub><br>切换楼层，找到地下圣堂和钟室。进入中殿，还能对照彩窗在白天和夜里的样子。<br><a href="https://ryanbowie.github.io/cathedral-benchmarks/builds/gpt-6.2-astra/">在线体验</a> · <a href="https://github.com/RyanBowie/cathedral-benchmarks/blob/main/reports/gpt-6.2-astra/BUILD-LOG.md">制作记录</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://ryanbowie.github.io/cat-benchmarks/cats/gpt-6.2-astra/"><img src="https://raw.githubusercontent.com/RyanBowie/cat-benchmarks/a41979fe290b1c979f769e1be6544757f5fe6e1d/assets/gpt-6.2-astra.jpg" alt="坐在圆台上的虎斑猫 Bramble" width="300"></a><br><b>Bramble</b><br><sub>RyanBowie · Astra 6.2 · 作者自述</sub><br>用羽毛逗逗这只虎斑猫，再摸摸它，看它慢慢眨眼。<br><a href="https://ryanbowie.github.io/cat-benchmarks/cats/gpt-6.2-astra/">在线体验</a> · <a href="https://github.com/RyanBowie/cat-benchmarks/tree/main/cats/gpt-6.2-astra">源码</a> · <a href="https://github.com/RyanBowie/cat-benchmarks">共同提示词</a></td>
<td width="50%" valign="top"><a href="https://racing-gpt-6.2-astra.biel.dev.br/"><img src="https://raw.githubusercontent.com/bielxdh3/Frontiers-Models/ef41c1da09d454d7240bdc0c9f137e9852f5eb33/benchmarks/racing/runs/gpt-astra-6.2-v3.4.1/source/verification/s1-reta-orla.png" alt="海滨直道上的红色跑车" width="300"></a><br><b>Costa Dourada</b><br><sub>bielxdh3 · Astra 6.2 · 作者自述</sub><br>选好赛车，和五名对手沿圣卢梅海岸飞驰，穿过村庄，驶入树林。<br><a href="https://racing-gpt-6.2-astra.biel.dev.br/">在线体验</a> · <a href="https://github.com/bielxdh3/Frontiers-Models/tree/main/benchmarks/racing/runs/gpt-astra-6.2-v3.4.1">源码与制作记录</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/abandoned-greenhouse-overgrown-mecha/"><img src="https://bench-portal.pages.dev/games/abandoned-greenhouse-overgrown-mecha/cover.webp" alt="温室里长满青苔的机器人" width="228"></a><br><b>苔藓守卫</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>蓝色蝴蝶唤醒了荒废温室里的机械守卫，蒲公英种子从机械生态缸里飘了出来。<br><a href="https://bench-portal.pages.dev/games/abandoned-greenhouse-overgrown-mecha/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/abandoned-greenhouse-overgrown-mecha">源码与说明</a></td>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/postman-on-fold/"><img src="https://bench-portal.pages.dev/games/postman-on-fold/cover.webp" alt="折痕隔开纸上山谷里的红色道路" width="228"></a><br><b>折页邮差</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>沿折痕拖动地图，把断开的红色道路接起来，让邮差骑车穿过折页。<br><a href="https://bench-portal.pages.dev/games/postman-on-fold/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/postman-on-fold">源码与说明</a></td>
</tr>
<tr>
<td width="50%" valign="top"><b>公元 320 年的罗马</b><br><sub>Peter Gostev · Astra 6.2 · 作者自述</sub><br>从斗兽场逛到台伯河岸，切换季节，观察城里建筑的影子如何变化。<br><a href="https://astra-rome.surge.sh/">在线体验</a> · <a href="https://x.com/petergostev/status/2123175702719824292">作者对照录屏</a></td>
<td width="50%" valign="top"><b>水景花园 · Astra</b><br><sub>outliner-coach · Astra 6.2 xhigh · 作者自述</sub><br>绕着沉木转动视角，翻看生物图鉴。点选鱼或水草，还能读到一句引文。<br><a href="https://outliner-coach.github.io/aquagarden-bench/versions/gpt-6-2-astra-xhigh/">在线体验</a> · <a href="https://github.com/outliner-coach/aquagarden-bench">源码与说明</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/escher-impossible-stairwell/"><img src="https://bench-portal.pages.dev/games/escher-impossible-stairwell/cover.webp" alt="彼此垂直的砂岩楼梯" width="300"></a><br><b>重力圣殿</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>跟着提灯人走上墙壁、穿过天花板。换一条走廊，重力的方向也跟着变。<br><a href="https://bench-portal.pages.dev/games/escher-impossible-stairwell/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/escher-impossible-stairwell">源码与说明</a></td>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/glassblower-molten-furnace/"><img src="https://bench-portal.pages.dev/games/glassblower-molten-furnace/cover.webp" alt="炉火前的吹管和炽热的玻璃" width="300"></a><br><b>吹玻璃工坊</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>调慢吹管转速，拖动进度条，看看熔融的玻璃怎么变成一只蓝色花瓶。<br><a href="https://bench-portal.pages.dev/games/glassblower-molten-furnace/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/glassblower-molten-furnace">源码与说明</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://html-toys.shuryne.com/works/sky-brick-isles/gpt-6.2-astra-max.html"><img src="https://raw.githubusercontent.com/Shuryne/html-toys/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/covers/sky-brick-isles/gpt-6.2-astra-max-576.webp" alt="小火车驶过云端积木岛之间的桥梁" width="300"></a><br><b>云海邮班</b><br><sub>Shuryne · Astra 6.2 Max · 作者自述</sub><br>跟着蒸汽火车穿过云间的桥梁，沿途经过三座积木浮岛上的风车、邮局和灯塔。<br><a href="https://html-toys.shuryne.com/works/sky-brick-isles/gpt-6.2-astra-max.html">在线体验</a> · <a href="https://github.com/Shuryne/html-toys/blob/main/public/works/sky-brick-isles/gpt-6.2-astra-max.html">源码</a> · <a href="https://github.com/Shuryne/html-toys/blob/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/assets/toys.js#L158-L164">模型出处</a></td>
<td width="50%" valign="top"><a href="https://html-toys.shuryne.com/works/koi-pond/gpt-6.2-astra-max.html"><img src="https://raw.githubusercontent.com/Shuryne/html-toys/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/covers/koi-pond/gpt-6.2-astra-max-576.webp" alt="锦鲤游过苔石环绕的水池" width="300"></a><br><b>听泉池</b><br><sub>Shuryne · Astra 6.2 Max · 作者自述</sub><br>绕着池塘找一找瀑布，再投下鱼食，看锦鲤从睡莲间游过来。<br><a href="https://html-toys.shuryne.com/works/koi-pond/gpt-6.2-astra-max.html">在线体验</a> · <a href="https://github.com/Shuryne/html-toys/blob/main/public/works/koi-pond/gpt-6.2-astra-max.html">源码</a> · <a href="https://github.com/Shuryne/html-toys/blob/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/assets/toys.js#L434-L440">模型出处</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://threeui.com/exuvia"><img src="https://threeui.com/social/pages/landing-pages/exuvia.jpg" alt="雨中机器人面罩上的红光" width="300"></a><br><b>Exuvia</b><br><sub>Meng To · Astra 6.2 xhigh · 作者自述</sub><br>移动指针，引导机器人扫视界面。留意玻璃按钮上慢慢汇聚、滴落的雨水。<br><a href="https://threeui.com/exuvia">在线体验</a> · <a href="https://x.com/MengTo/status/2129137723466539450">作者原帖</a> · <a href="https://github.com/MengTo/Skills">实现方法</a></td>
<td width="50%" valign="top"><a href="https://threeui.com/cloud-pass"><img src="https://threeui.com/social/pages/landing-pages/cloud-pass.jpg" alt="通向云中城堡的山路" width="300"></a><br><b>Cloud Pass</b><br><sub>Meng To · Astra 6.2 · 作者自述</sub><br>滚动鼠标，扩大骑手周围的鱼眼视野。近处的公路不断循环，远山则缓缓后退。<br><a href="https://threeui.com/cloud-pass">在线体验</a> · <a href="https://x.com/MengTo/status/2125995984400654658">作者原帖</a> · <a href="https://github.com/MengTo/Skills">实现方法</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/clockwork-nightingale/"><img src="https://bench-portal.pages.dev/games/clockwork-nightingale/cover.webp" alt="机械鸟内部的黄铜齿轮和带凸钉的滚筒" width="300"></a><br><b>机械夜莺</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>切换到自由视角，绕到夜莺翅膀下方，看看黄铜齿轮、凸轮和风箱如何装在一起。<br><a href="https://bench-portal.pages.dev/games/clockwork-nightingale/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/clockwork-nightingale">源码与说明</a></td>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/micro-terrarium-ant-megacity/"><img src="https://bench-portal.pages.dev/games/micro-terrarium-ant-megacity/cover.webp" alt="放大镜下的蚂蚁和纵横交错的蚁道" width="300"></a><br><b>玻璃蚁巢</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>沿着蚁道拖动放大镜，从切叶蚁的菌圃一路看到育幼室。<br><a href="https://bench-portal.pages.dev/games/micro-terrarium-ant-megacity/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/micro-terrarium-ant-megacity">源码与说明</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/ocean-waves-tsunami-ukiyoe/"><img src="https://bench-portal.pages.dev/games/ocean-waves-tsunami-ukiyoe/cover.webp" alt="巨浪下的小船和远处的富士山" width="300"></a><br><b>神奈川冲浪里 · 3D</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>三艘船随波起伏，透过卷起的浪头可以望见富士山。<br><a href="https://bench-portal.pages.dev/games/ocean-waves-tsunami-ukiyoe/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/ocean-waves-tsunami-ukiyoe">源码与说明</a></td>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/origami-phoenix-rebirth/"><img src="https://bench-portal.pages.dev/games/origami-phoenix-rebirth/cover.webp" alt="夕阳前的红金色折纸凤凰" width="300"></a><br><b>折纸凤凰</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>一张红纸沿折痕收拢成凤凰，展开金色尾羽，飞过神社上空。<br><a href="https://bench-portal.pages.dev/games/origami-phoenix-rebirth/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/origami-phoenix-rebirth">源码与说明</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/bioluminescent-abyss-bathysphere/"><img src="https://bench-portal.pages.dev/games/bioluminescent-abyss-bathysphere/cover.webp" alt="火山海床上方的巨鱿" width="300"></a><br><b>深海潜水球</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>切到舱内视角，发出声呐脉冲，在海底热液喷口上方寻找巨鱿。<br><a href="https://bench-portal.pages.dev/games/bioluminescent-abyss-bathysphere/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/bioluminescent-abyss-bathysphere">源码与说明</a></td>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/storm-in-bottle/"><img src="https://bench-portal.pages.dev/games/storm-in-bottle/cover.webp" alt="玻璃瓶里在风浪中颠簸的三桅船" width="300"></a><br><b>瓶中风暴</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>摇一摇玻璃瓶，浪头从三桅船底下涌过，桌上的光斑也随之晃动。<br><a href="https://bench-portal.pages.dev/games/storm-in-bottle/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/storm-in-bottle">源码与说明</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/kintsugi-alchemist-monolith/"><img src="https://bench-portal.pages.dev/games/kintsugi-alchemist-monolith/cover.webp" alt="池面上方镶着金边的青瓷碎片" width="300"></a><br><b>金缮庭院</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>青瓷瓶在庭院水池上方碎成四十片。碎片重新拼合时，金线沿着裂纹连成一片。<br><a href="https://bench-portal.pages.dev/games/kintsugi-alchemist-monolith/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/kintsugi-alchemist-monolith">源码与说明</a></td>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/miniature-terracotta-train/"><img src="https://bench-portal.pages.dev/games/miniature-terracotta-train/cover.webp" alt="亮着车灯的小火车驶过雪谷" width="300"></a><br><b>午夜高山小火车</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>沿着工作台上的微缩铁路，看绿色蒸汽机车驶出隧道，开上七孔高架桥。<br><a href="https://bench-portal.pages.dev/games/miniature-terracotta-train/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/miniature-terracotta-train">源码与说明</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/cyber-bonsai-circuit-tree/"><img src="https://bench-portal.pages.dev/games/cyber-bonsai-circuit-tree/cover.webp" alt="电路板上的青铜树根和两支发光的电子管" width="300"></a><br><b>电路盆景</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>沿着青铜树干往上看，光脉冲从电路板一路传到枝头的梅花。<br><a href="https://bench-portal.pages.dev/games/cyber-bonsai-circuit-tree/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/cyber-bonsai-circuit-tree">源码与说明</a></td>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/vhs-crt-arcade-corner-90s/"><img src="https://bench-portal.pages.dev/games/vhs-crt-arcade-corner-90s/cover.webp" alt="相邻两台显像管显示器上的彩条和霓虹公路" width="300"></a><br><b>午夜录像室</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>回到 1994 年的录像剪辑室，调节录像机的磁迹，或按下消磁键，看波纹扫过屏幕。<br><a href="https://bench-portal.pages.dev/games/vhs-crt-arcade-corner-90s/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/vhs-crt-arcade-corner-90s">源码与说明</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/sunlit-vase-caustics/"><img src="https://bench-portal.pages.dev/games/sunlit-vase-caustics/cover.webp" alt="光线穿过插着玫瑰的玻璃瓶，落在木桌上" width="300"></a><br><b>窗边的花瓶</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>轻推带竖纹的玻璃花瓶，桌上的光斑跟着水波晃动，渐渐平静下来。<br><a href="https://bench-portal.pages.dev/games/sunlit-vase-caustics/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/sunlit-vase-caustics">源码与说明</a></td>
<td width="50%" valign="top"><a href="https://bench-portal.pages.dev/games/hyperbolic-mirror-kaleidoscope-palace/"><img src="https://bench-portal.pages.dev/games/hyperbolic-mirror-kaleidoscope-palace/cover.webp" alt="蓝金色拱门在铺着花砖的大厅里反复映现" width="300"></a><br><b>无尽镜宫</b><br><sub>alesha-pro · Astra 6.2 xhigh · 作者自述</sub><br>飞过铺着花砖的长廊，调整折叠角度，看一道拱门如何在镜中不断重复。<br><a href="https://bench-portal.pages.dev/games/hyperbolic-mirror-kaleidoscope-palace/">在线体验</a> · <a href="https://github.com/alesha-pro/bench-portal/tree/main/games/hyperbolic-mirror-kaleidoscope-palace">源码与说明</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://lab.finiyang.com/play/sanxingdui-astra/"><img src="https://raw.githubusercontent.com/finiking/model-lab/28027379ce50291e3546401c5c951c7e81ea38fc/previews/sanxingdui.jpg" alt="暗色展柜里的青铜神树和面具" width="300"></a><br><b>三星堆青铜神树</b><br><sub>Fini Yang · Astra 6.2 xhigh · 作者自述</sub><br>在青铜树枝间找齐九只神鸟，再看二号祭祀坑的地层剖面。<br><a href="https://lab.finiyang.com/play/sanxingdui-astra/">在线体验</a> · <a href="https://github.com/finiking/model-lab/tree/main/specimens/sanxingdui">源码与说明</a></td>
<td width="50%" valign="top"><a href="https://lab.finiyang.com/play/dunhuang-mogao-astra/"><img src="https://raw.githubusercontent.com/finiking/model-lab/28027379ce50291e3546401c5c951c7e81ea38fc/previews/dunhuang-mogao.jpg" alt="九层楼与楼后大佛的剖面" width="300"></a><br><b>莫高窟第 96 窟</b><br><sub>Fini Yang · Astra 6.2 xhigh · 作者自述</sub><br>把九层楼向外移开，看看整尊坐佛在洞窟里占了多大空间。<br><a href="https://lab.finiyang.com/play/dunhuang-mogao-astra/">在线体验</a> · <a href="https://github.com/finiking/model-lab/tree/main/specimens/dunhuang-mogao">源码与说明</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://lab.finiyang.com/play/west-lake-astra/"><img src="https://raw.githubusercontent.com/finiking/model-lab/28027379ce50291e3546401c5c951c7e81ea38fc/previews/west-lake.jpg" alt="湖面上的木拱桥和船" width="300"></a><br><b>宋式贯木虹桥</b><br><sub>Fini Yang · Astra 6.2 xhigh · 作者自述</sub><br>从湖边全景切到分解图，看看木梁怎样交错咬合，不用铁钉就能搭成桥拱。<br><a href="https://lab.finiyang.com/play/west-lake-astra/">在线体验</a> · <a href="https://github.com/finiking/model-lab/tree/main/specimens/west-lake">源码与说明</a></td>
<td width="50%" valign="top"><a href="https://lab.finiyang.com/play/xuankong-temple-astra/"><img src="https://raw.githubusercontent.com/finiking/model-lab/28027379ce50291e3546401c5c951c7e81ea38fc/previews/xuankong-temple.jpg" alt="悬崖上的寺院和角落里的横梁示意图" width="300"></a><br><b>恒山悬空寺</b><br><sub>Fini Yang · Astra 6.2 xhigh · 作者自述</sub><br>把寺院从岩壁上移开，看看支撑楼阁的横梁有多长一截嵌在山里。<br><a href="https://lab.finiyang.com/play/xuankong-temple-astra/">在线体验</a> · <a href="https://github.com/finiking/model-lab/tree/main/specimens/xuankong-temple">源码与说明</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://lab.finiyang.com/play/potala-palace-astra/"><img src="https://raw.githubusercontent.com/finiking/model-lab/28027379ce50291e3546401c5c951c7e81ea38fc/previews/potala-palace.jpg" alt="雪山前的白墙与金顶" width="300"></a><br><b>布达拉宫</b><br><sub>Fini Yang · Astra 6.2 xhigh · 作者自述</sub><br>沿着山坡上的折梯一路向上，再切开红宫，看看里面的鎏金灵塔。<br><a href="https://lab.finiyang.com/play/potala-palace-astra/">在线体验</a> · <a href="https://github.com/finiking/model-lab/tree/main/specimens/potala-palace">源码与说明</a></td>
<td width="50%" valign="top"><a href="https://lab.finiyang.com/play/kowloon-walled-astra/"><img src="https://raw.githubusercontent.com/finiking/model-lab/28027379ce50291e3546401c5c951c7e81ea38fc/previews/kowloon-walled.jpg" alt="掠过密集楼群的客机" width="300"></a><br><b>九龙城寨</b><br><sub>Fini Yang · Astra 6.2 xhigh · 作者自述</sub><br>客机低飞，准备在启德机场降落。到楼下的霓虹招牌间找找那家烧腊店。<br><a href="https://lab.finiyang.com/play/kowloon-walled-astra/">在线体验</a> · <a href="https://github.com/finiking/model-lab/tree/main/specimens/kowloon-walled">源码与说明</a></td>
</tr>
</table>

## 3D · Sol 6.2

作者录屏和《近日点》来自发布前的测试。木构小楼及其后的作品均在发布后分享。模型标注来自创作者。

<table>
<tr>
<td width="50%" valign="top"><a href="https://x.com/Mr_Salio/status/2119437812604838342"><img src="https://pbs.twimg.com/amplify_video_thumb/2119437684120707072/img/hWdo-zoXb1i1TRWG.jpg" alt="神殿与行星 · @Mr_Salio" width="228"></a><br><b>神殿与行星</b><br><sub>@Mr_Salio</sub><br>神殿、云层与高悬空中的巨型行星。创作者称未使用外部素材。<br><a href="https://x.com/Mr_Salio/status/2119437812604838342">录屏原帖</a></td>
<td width="50%" valign="top"><a href="https://x.com/TokenGremlin/status/2119409785900552548"><img src="https://pbs.twimg.com/amplify_video_thumb/2119409755286384640/img/FUyYzAl2XbSN0HDB.jpg" alt="从白昼到夜晚的村庄 · @TokenGremlin" width="228"></a><br><b>从白昼到夜晚的村庄</b><br><sub>@TokenGremlin</sub><br>单个 Three.js HTML 文件中的河流与樱花，光线随时间变化。<br><a href="https://x.com/TokenGremlin/status/2119409785900552548">录屏原帖</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://x.com/teddyaisi/status/2119503047646908664"><img src="https://pbs.twimg.com/amplify_video_thumb/2119501790601416704/img/i9BaBVQpTiUsxyhD.jpg" alt="单个 HTML 文件打造的城市 · @teddyaisi" width="228"></a><br><b>单个 HTML 文件打造的城市</b><br><sub>@teddyaisi</sub><br>Three.js 城市。作者称场景可交互且能离线运行。<br><a href="https://x.com/teddyaisi/status/2119503047646908664">录屏原帖</a></td>
<td width="50%" valign="top"><a href="https://x.com/Khazix0918/status/2119507514459144677"><img src="https://pbs.twimg.com/amplify_video_thumb/2119507467990413312/img/dCMmCV5ohy_PaqTY.jpg" alt="时间尽头 · @Khazix0918" width="228"></a><br><b>时间尽头</b><br><sub>@Khazix0918</sub><br>可用鼠标交互的 Three.js 环境。创作者分享了任务说明。<br>Sol，作者称经路由使用<br><a href="https://x.com/Khazix0918/status/2119507514459144677">录屏原帖</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://x.com/AnikaCodes/status/2119858362318033315"><img src="https://pbs.twimg.com/amplify_video_thumb/2119849730087833600/img/ieJLfQURTiMhfGWt.jpg" alt="从夏入冬 · @AnikaCodes" width="228"></a><br><b>从夏入冬</b><br><sub>@AnikaCodes</sub><br>玻璃罩中的微缩世界：湖面结冰，树木覆白。<br><a href="https://x.com/AnikaCodes/status/2119858362318033315">录屏原帖</a></td>
<td width="50%" valign="top"><a href="https://x.com/marcthecreatorr/status/2119437126194335764"><img src="https://pbs.twimg.com/amplify_video_thumb/2119436763835854848/img/KsFMXlW6f3Tq1QSc.jpg" alt="帆船 · @marcthecreatorr" width="228"></a><br><b>帆船</b><br><sub>@marcthecreatorr</sub><br>船舱内部、反射光线与昼夜循环。作者称作品为单个 Three.js HTML 文件，未使用外部 3D 素材。<br><a href="https://x.com/marcthecreatorr/status/2119437126194335764">录屏原帖</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://x.com/mirochill/status/2119886504751194537"><img src="https://pbs.twimg.com/amplify_video_thumb/2119886262043639809/img/-KGR-EqmRFBBH_OC.jpg" alt="厨房场景 · @mirochill" width="228"></a><br><b>厨房场景</b><br><sub>@mirochill</sub><br>作者放宽布局要求，观察模型如何安排厨房。<br><a href="https://x.com/mirochill/status/2119886504751194537">录屏原帖</a></td>
<td width="50%" valign="top"><a href="https://x.com/Huoimo/status/2119721282170425584"><img src="https://pbs.twimg.com/amplify_video_thumb/2119719941834162176/img/Smse4dp4h5m_TgG3.jpg" alt="数学狮子 · @Huoimo" width="228"></a><br><b>数学狮子</b><br><sub>@Huoimo</sub><br>作者称狮身由有符号距离场构建，鬃毛则由发丝组成。<br><a href="https://x.com/Huoimo/status/2119721282170425584">录屏原帖</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://x.com/dragono64v/status/2120545025893474415"><img src="https://pbs.twimg.com/amplify_video_thumb/2120544954028273664/img/MW3Rlkiste-jkTTx.jpg" alt="机械蝴蝶 · @dragono64v" width="228"></a><br><b>机械蝴蝶</b><br><sub>@dragono64v</sub><br>齿轮带动铰接的翅膀张合。<br><a href="https://x.com/dragono64v/status/2120545025893474415">录屏原帖</a></td>
<td width="50%" valign="top"><a href="https://x.com/Cayden970207/status/2119464819229344113"><img src="https://pbs.twimg.com/amplify_video_thumb/2119464225299152896/img/ZysGDL457Z-2Myr9.jpg" alt="龙卷风 · @Cayden970207" width="228"></a><br><b>龙卷风</b><br><sub>@Cayden970207</sub><br>可交互龙卷风。原帖附提示词，作者称单次生成。<br>Sol Max，作者称经路由使用<br><a href="https://x.com/Cayden970207/status/2119464819229344113">录屏原帖</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://x.com/pankajkumar_dev/status/2119469657291997366"><img src="https://pbs.twimg.com/amplify_video_thumb/2119468024617160704/img/cCAWrs6LweOR2fYT.jpg" alt="黑洞引力透镜 · @pankajkumar_dev" width="228"></a><br><b>黑洞引力透镜</b><br><sub>@pankajkumar_dev</sub><br>发光吸积盘，以及对引力透镜效应的视觉呈现。<br><a href="https://x.com/pankajkumar_dev/status/2119469657291997366">录屏原帖</a></td>
<td width="50%" valign="top"><a href="https://x.com/pankajkumar_dev/status/2119465155109196254"><img src="https://pbs.twimg.com/amplify_video_thumb/2119464782411780096/img/6Oce_2WAtZ9DVeIg.jpg" alt="超新星 · @pankajkumar_dev" width="228"></a><br><b>超新星</b><br><sub>@pankajkumar_dev</sub><br>通过代码呈现恒星坍缩与向外扩张的冲击波。<br><a href="https://x.com/pankajkumar_dev/status/2119465155109196254">录屏原帖</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://x.com/Thomas_jorgen/status/2119673965576655211"><img src="https://pbs.twimg.com/amplify_video_thumb/2119673512298487808/img/QIzbsMnZoa3KfSZh.jpg" alt="太空海盗 · @Thomas_jorgen" width="228"></a><br><b>太空海盗</b><br><sub>@Thomas_jorgen</sub><br>在连续的太空场景里招募船员、交易和管理资源。<br>通过 TesanaAI 使用 Sol<br><a href="https://x.com/Thomas_jorgen/status/2119673965576655211">录屏原帖</a></td>
<td width="50%" valign="top"><a href="https://finiking.github.io/model-lab/play/perihelion-sol/"><img src="https://raw.githubusercontent.com/finiking/model-lab/71e379ca9c4f9c733d1b0b846d41aaf4ff68bbb8/play/perihelion-sol/cover.jpg" alt="Perihelion · Sol · Fini Yang" width="228"></a><br><b>近日点 · Perihelion</b><br><sub>Fini Yang · Sol，作者报告的发布前测试</sub><br>鹈鹕骑车冲上竖环，倒挂穿过日食。可拖动时间轴并切换机位；模型路由未核实。<br><a href="https://finiking.github.io/model-lab/play/perihelion-sol/">体验</a> · <a href="https://github.com/finiking/model-lab/tree/main/demos/pelican-perihelion">提示词、源码与模型对照</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://blenderbench.realityreprojector.com/runs/concept-to-model__gpt-6.2-sol-think-xhigh__r1__20261118-052610"><img src="https://blenderbench.realityreprojector.com/api/renders/concept-to-model__gpt-6.2-sol-think-xhigh__r1__20261118-052610/hero.png?width=640" alt="瓦屋顶下的木梁和石墙" width="228"></a><br><b>木构小楼</b><br><sub>BlenderBench · Sol 6.2 xhigh · 作者报告</sub><br>旋转模型，近看 Sol 根据概念图搭出的屋瓦、木梁和石墙。<br><a href="https://blenderbench.realityreprojector.com/runs/concept-to-model__gpt-6.2-sol-think-xhigh__r1__20261118-052610">渲染图与运行记录</a> · <a href="https://www.reddit.com/r/OpenAI/comments/1xzoup6/my_personal_project_blender_bench_gpt_62_astra/">作者原帖</a></td>
<td width="50%" valign="top"><a href="https://github.com/Ma-Jt/fernbend-cottage"><img src="https://raw.githubusercontent.com/Ma-Jt/fernbend-cottage/632427630c57933f840bd78d4feb1a7ada64de21/%E8%95%A8%E6%B9%BE%E5%B0%8F%E7%AD%91-%E5%AE%9E%E6%B5%8B%E9%A2%84%E8%A7%88.jpg" alt="溪边小屋的高山墙与圆形阁楼窗" width="228"></a><br><b>蕨湾小筑</b><br><sub>Ma-Jt · Sol 6.2 · 作者报告</sub><br>切换到茶席视角，分别开关桌上的油灯和小屋灯光。单文件 HTML 可离线打开。<br><a href="https://github.com/Ma-Jt/fernbend-cottage">HTML 源码与预览</a></td>
</tr>
<tr>
<td width="50%" valign="top"><b>SKYDECK 747-8 航空摄影棚</b><br><sub>su600 · Sol 6.2 · 作者报告</sub><br>为代码生成的 747-8 选好拍摄角度，收起起落架或放下襟翼，再导出照片或当前姿态的飞机模型。<br><a href="https://747.su600.cn/studio/">体验</a> · <a href="https://github.com/su600/747-studio">源码</a></td>
<td width="50%" valign="top"><b>漫步卡拉奥拉</b><br><sub>germago00 · Sol 6.2 · 作者报告</sub><br>从市政厅走到拉索广场。在地图上点选建筑，再翻看实景照片，对照沿街外墙的细节。<br><a href="https://germago00.github.io/plaza-del-raso-calahorra/sol62/">体验</a> · <a href="https://germago00.github.io/plaza-del-raso-calahorra/sol62/fuentes.html">照片与数据</a> · <a href="https://github.com/germago00/plaza-del-raso-calahorra">源码</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/BIXXEZ/panelka-bench/tree/main/results/01_gpt_62_sol/renders"><img src="https://raw.githubusercontent.com/BIXXEZ/panelka-bench/fe77b73ecc84bcd44cfb5bc31c3a565635fa7342/results/01_gpt_62_sol/renders/01_hero_34_day.jpg" alt="树木掩映下的五层住宅楼和封闭式阳台" width="300"></a><br><b>预制板住宅小区</b><br><sub>BIXXEZ · Sol 6.2 · 作者自述</sub><br>六张 Blender 渲染图，既能看清院落全貌，也能近看阳台和楼门前的长椅。<br><a href="https://github.com/BIXXEZ/panelka-bench/tree/main/results/01_gpt_62_sol/renders">六个视角</a> · <a href="https://github.com/BIXXEZ/panelka-bench">同题对照</a></td>
<td width="50%" valign="top"><a href="https://kostikoneuro.github.io/gpt-6-2-sol-solo/5-hamsters/?lang=en"><img src="https://kostikoneuro.github.io/gpt-6-2-sol-solo/media/t5.jpg" alt="仓鼠在滑梯和绿色跑轮旁攀爬" width="300"></a><br><b>Burrowdays</b><br><sub>KostiKoNeuro · Sol 6.2 · 作者自述</sub><br>看仓鼠趴在滑梯上滑下来，再加快时间，翻看日志里的新生记录。<br><a href="https://kostikoneuro.github.io/gpt-6-2-sol-solo/5-hamsters/?lang=en">演示与记录</a> · <a href="https://github.com/KostiKoNeuro/gpt-6-2-sol-solo/tree/main/5-hamsters/game">源码</a></td>
</tr>
<tr>
<td width="50%" valign="top"><b>Elementa</b><br><sub>TheOrcDev · Sol 6.2 Ultra · 作者自述</sub><br>点选雕塑，近看浪尖，或绕着龙卷风转一圈。题目与 Astra 的 Elemental Atlas 相同。<br><a href="https://4elements.dev/?model=sol-6.2-ultra">在线体验</a> · <a href="https://github.com/TheOrcDev/4elements/tree/main/apps/sol-6.2-ultra">源码</a> · <a href="https://github.com/TheOrcDev/4elements">同题对照</a></td>
<td width="50%" valign="top"><a href="https://raw.githubusercontent.com/dilemma017/ai-demos/main/demos/checkmate-in-30-seconds/comparison.mp4"><img src="https://raw.githubusercontent.com/dilemma017/ai-demos/ec5dc009372548b57803e1cd91d88aefa5051632/demos/checkmate-in-30-seconds/preview.jpg" alt="上图是 Sol 的俯视棋盘，下图是 Sonnet 的低机位画面" width="174"></a><br><b>30 秒将杀</b><br><sub>dilemma017 · Sol 6.2 · 作者自述</sub><br>上下两盘棋同时回放墨菲的「歌剧院之局」。上方是 Sol 的 Blender 动画，下方是 Sonnet 5.5 的版本。图中 Sol 费用由作者根据不完整的用量记录估算。<br><a href="https://raw.githubusercontent.com/dilemma017/ai-demos/main/demos/checkmate-in-30-seconds/comparison.mp4">对照视频</a> · <a href="https://github.com/dilemma017/ai-demos/tree/main/demos/checkmate-in-30-seconds">提示词与源码</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://ryanbowie.github.io/cat-benchmarks/cats/gpt-6.2-sol/"><img src="https://raw.githubusercontent.com/RyanBowie/cat-benchmarks/a41979fe290b1c979f769e1be6544757f5fe6e1d/assets/gpt-6.2-sol.jpg" alt="Sol 做的橘猫 Miso" width="300"></a><br><b>Miso</b><br><sub>RyanBowie · Sol 6.2 · 作者自述</sub><br>对橘猫慢慢眨眼，或是移动羽毛，看看它的视线往哪儿转。<br><a href="https://ryanbowie.github.io/cat-benchmarks/cats/gpt-6.2-sol/">在线体验</a> · <a href="https://github.com/RyanBowie/cat-benchmarks/tree/main/cats/gpt-6.2-sol">源码</a> · <a href="https://github.com/RyanBowie/cat-benchmarks">共同提示词</a></td>
<td width="50%" valign="top"><a href="https://racing-gpt-6.2-sol.biel.dev.br/"><img src="https://raw.githubusercontent.com/bielxdh3/Frontiers-Models/ef41c1da09d454d7240bdc0c9f137e9852f5eb33/benchmarks/racing/runs/gpt-6.2-sol-v3.5/source/verification/s1-reta-orla.png" alt="海滨直道上的红色跑车" width="300"></a><br><b>Corsa di Vetra</b><br><sub>bielxdh3 · Sol 6.2 · 作者自述</sub><br>在日落时分或夜幕下挑战 Cala di Vetra 赛道，沿海岸一路开到崖顶。<br><a href="https://racing-gpt-6.2-sol.biel.dev.br/">在线体验</a> · <a href="https://github.com/bielxdh3/Frontiers-Models/tree/main/benchmarks/racing/runs/gpt-6.2-sol-v3.5">源码与制作记录</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://wisewong.com/projects/prompt-eval/works/guangzhou-arcade/index-sol.html"><img src="https://raw.githubusercontent.com/WiseWong6/wise-prompt-eval/main/works/guangzhou-arcade/preview/sol-stage.webp" alt="广州骑楼微缩街景与湿路面上的倒影" width="228"></a><br><b>黄昏雨后广州骑楼</b><br><sub>WiseWong6 · Sol 6.2 Ultra · 作者自述</sub><br>转动镜头看骑楼街角。灯光随低音明暗起伏，每个节拍都会在积水中激起涟漪。<br><a href="https://wisewong.com/projects/prompt-eval/works/guangzhou-arcade/index-sol.html">在线体验</a> · <a href="https://github.com/WiseWong6/wise-prompt-eval/blob/main/works/guangzhou-arcade/README-sol.md">制作记录</a></td>
<td width="50%" valign="top"><b>水景花园 · Sol</b><br><sub>outliner-coach · Sol 6.2 xhigh · 作者自述</sub><br>切换白天、黄昏和夜间的光照，暂停鱼群游动，细看缸内的布景。<br><a href="https://outliner-coach.github.io/aquagarden-bench/versions/gpt-6-2-sol-xhigh/">在线体验</a> · <a href="https://github.com/outliner-coach/aquagarden-bench">源码与说明</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://satsuki-c6s.github.io/ai-3d-films/sl-sol62.html"><img src="https://raw.githubusercontent.com/satsuki-c6s/ai-3d-films/d12624e4141edb6447247fc850aa9c2bdf0e4aea/images/sl-sol62.jpg" alt="蒸汽中的车轮与连杆" width="300"></a><br><b>春日蒸汽列车</b><br><sub>satsuki-c6s · Sol 6.2 High · 作者自述</sub><br>蒸汽机车驶出隧道，沿着小河穿过油菜花田。这段 Three.js 短片每 50 秒循环一次。<br><a href="https://satsuki-c6s.github.io/ai-3d-films/sl-sol62.html">在线体验</a> · <a href="https://github.com/satsuki-c6s/ai-3d-films">源码与说明</a></td>
<td width="50%" valign="top"><a href="https://dmoliveira.github.io/renderfolio/?detail=003/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/60a03f2ea503ad87d631a9b28c14403e06e1153a/public/runs/003/sol/01/preview.jpg" alt="彩色弹珠、螺旋轨道与链条升降机" width="300"></a><br><b>Marble Works 弹珠机</b><br><sub>dmoliveira · Sol 6.2 xhigh · 作者自述</sub><br>选中一颗弹珠，跟着它乘链条升到高处，再沿螺旋轨道滚下来。<br><a href="https://dmoliveira.github.io/renderfolio/?detail=003/sol/01">在线体验</a> · <a href="https://github.com/dmoliveira/renderfolio/tree/main/public/runs/003/sol/01">源码与运行记录</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://liwang2013.github.io/ship-in-a-bottle/gpt-6.2-sol.html"><img src="https://raw.githubusercontent.com/liwang2013/ship-in-a-bottle/main/screenshots/gpt-6.2-sol-tempest.webp" alt="两支蜡烛之间的玻璃瓶与微型帆船" width="300"></a><br><b>体素瓶中船</b><br><sub>liwang2013 · Sol 6.2 · 作者自述</sub><br>拖动瓶子的一端，让瓶身倾斜，再把瓶里的天气从晴天切换到暴风雨。<br><a href="https://liwang2013.github.io/ship-in-a-bottle/gpt-6.2-sol.html">在线体验</a> · <a href="https://github.com/liwang2013/ship-in-a-bottle/blob/main/gpt-6.2-sol.html">源码</a> · <a href="https://github.com/liwang2013/ship-in-a-bottle">模型出处</a></td>
<td width="50%" valign="top"><a href="https://liwang2013.github.io/pandora/gpt-6.2-sol.html"><img src="https://raw.githubusercontent.com/liwang2013/pandora/main/assets/screenshots/gpt-6.2-sol/night.webp" alt="月光下的小溪和发光的植物" width="300"></a><br><b>潘多拉山谷编辑器</b><br><sub>liwang2013 · Sol 6.2 · 作者自述</sub><br>更换随机种子，生成不同的山谷。等到入夜，再去看看发光的森林。<br><a href="https://liwang2013.github.io/pandora/gpt-6.2-sol.html">在线体验</a> · <a href="https://github.com/liwang2013/pandora/blob/main/gpt-6.2-sol.html">源码</a> · <a href="https://github.com/liwang2013/pandora">模型出处</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://liwang2013.github.io/ministry-of-magic/gpt-6.2-sol.html"><img src="https://raw.githubusercontent.com/liwang2013/ministry-of-magic/main/screenshots/gpt-6.2-sol-atrium.jpg" alt="绿色瓷砖中庭里的金色雕像" width="300"></a><br><b>魔法部</b><br><sub>liwang2013 · Sol 6.2 · 作者自述</sub><br>在 20 世纪 20 年代的巴黎向橱窗施法，再搭地铁穿越到 90 年代的地下中庭。<br><a href="https://liwang2013.github.io/ministry-of-magic/gpt-6.2-sol.html">在线体验</a> · <a href="https://github.com/liwang2013/ministry-of-magic/blob/main/gpt-6.2-sol.html">源码</a> · <a href="https://github.com/liwang2013/ministry-of-magic">模型出处</a></td>
<td width="50%" valign="top"><a href="https://liwang2013.github.io/super-nintendo/gpt-6.2-sol.html"><img src="https://raw.githubusercontent.com/liwang2013/super-nintendo/main/screenshots/gpt-6.2-sol.webp" alt="彩色乐园里的高塔、管道与城堡" width="300"></a><br><b>超级任天堂世界</b><br><sub>liwang2013 · Sol 6.2 · 作者自述</sub><br>跳起来顶星星方块，收集五枚金币，再依次踩响三面鼓，打开城堡大门。<br><a href="https://liwang2013.github.io/super-nintendo/gpt-6.2-sol.html">在线体验</a> · <a href="https://github.com/liwang2013/super-nintendo/blob/main/gpt-6.2-sol.html">源码</a> · <a href="https://github.com/liwang2013/super-nintendo">模型出处</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://metrix187.github.io/jelly-animals/models/gpt-6-2-sol/bunny/"><img src="https://raw.githubusercontent.com/Metrix187/jelly-animals/main/models/gpt-6-2-sol/bunny/preview.gif" alt="三只半透明的粉色果冻兔" width="300"></a><br><b>Bunny Jellies</b><br><sub>Metrix187 · Sol 6.2 High · 作者自述</sub><br>抛起果冻兔，调节它落地时的弹性。喂它吃胡萝卜，再关灯看肚子发光。Sol 使用了项目共用的物理引擎。<br><a href="https://metrix187.github.io/jelly-animals/models/gpt-6-2-sol/bunny/">在线体验</a> · <a href="https://github.com/Metrix187/jelly-animals/tree/main/models/gpt-6-2-sol/bunny">源码</a> · <a href="https://github.com/Metrix187/jelly-animals">共用引擎</a></td>
<td width="50%" valign="top"><a href="https://dmoliveira.github.io/renderfolio/?detail=001/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/e6a34dbc7b6a8291650af349e6a32690b40f4c8b/public/runs/001/sol/01/preview.jpg" alt="透明表盘下的金色齿轮" width="300"></a><br><b>Aurel 机械表</b><br><sub>dmoliveira · Sol 6.2 xhigh · 作者自述</sub><br>放大擒纵机构，暂停齿轮转动，再翻到表背观察机芯。<br><a href="https://dmoliveira.github.io/renderfolio/?detail=001/sol/01">在线体验</a> · <a href="https://github.com/dmoliveira/renderfolio/tree/main/public/runs/001/sol/01">源码与运行记录</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://liwang2013.github.io/christmas-snow-globe/v2/gpt-6.2-sol.html"><img src="https://raw.githubusercontent.com/liwang2013/christmas-snow-globe/b3f178e81764171420c1fca160424ed23610385c/screenshots/v2/gpt-6.2-sol-night.webp" alt="水晶球里，雪橇飞过亮着灯的小木屋" width="300"></a><br><b>圣诞水晶球</b><br><sub>liwang2013 · Sol 6.2 xhigh · 作者自述</sub><br>摇动水晶球，让雪花飞舞起来。再从清晨切到夜晚，看木屋亮起灯。<br><a href="https://liwang2013.github.io/christmas-snow-globe/v2/gpt-6.2-sol.html">体验第二版</a> · <a href="https://github.com/liwang2013/christmas-snow-globe/blob/main/v2/gpt-6.2-sol.html">源码</a> · <a href="https://github.com/liwang2013/christmas-snow-globe">同题提示词</a></td>
<td width="50%" valign="top"><a href="https://dmoliveira.github.io/renderfolio/?detail=201/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/8338c73df634eb5cd609089109be9c72fe3b0f3c/public/runs/201/sol/01/preview.jpg" alt="交叠的光圈叶片与转角滑块" width="300"></a><br><b>机械光圈</b><br><sub>dmoliveira · Sol 6.2 xhigh · 作者自述</sub><br>转动调节环，观察叶片如何交叠，比较光圈直径和面积的变化曲线。<br><a href="https://dmoliveira.github.io/renderfolio/?detail=201/sol/01">在线体验</a> · <a href="https://github.com/dmoliveira/renderfolio/tree/main/public/runs/201/sol/01">源码与运行记录</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://satsuki-c6s.github.io/ai-3d-films/sky-sol62.html"><img src="https://raw.githubusercontent.com/satsuki-c6s/ai-3d-films/c5541468e26f1a96e2b170023e7fa6b23e43d041/images/sky-sol62.jpg" alt="云层上方的浮岛和穹顶高塔" width="300"></a><br><b>空中都市</b><br><sub>satsuki-c6s · Sol 6.2 High · 作者自述</sub><br>鸟群掠过浮空城的穹顶，云间还有一头游动的巨鲸。<br><a href="https://satsuki-c6s.github.io/ai-3d-films/sky-sol62.html">在线体验</a> · <a href="https://github.com/satsuki-c6s/ai-3d-films/blob/main/sky-sol62.html">源码</a> · <a href="https://github.com/satsuki-c6s/ai-3d-films">制作说明</a></td>
<td width="50%" valign="top"><a href="https://satsuki-c6s.github.io/ai-3d-films/umi-sol62.html"><img src="https://raw.githubusercontent.com/satsuki-c6s/ai-3d-films/c5541468e26f1a96e2b170023e7fa6b23e43d041/images/umi-sol62.jpg" alt="发光水母群中的黄色潜水艇" width="300"></a><br><b>深海</b><br><sub>satsuki-c6s · Sol 6.2 High · 作者自述</sub><br>黄色潜水艇照亮成群的水母，随后镜头里出现了一个庞然大物。<br><a href="https://satsuki-c6s.github.io/ai-3d-films/umi-sol62.html">在线体验</a> · <a href="https://github.com/satsuki-c6s/ai-3d-films/blob/main/umi-sol62.html">源码</a> · <a href="https://github.com/satsuki-c6s/ai-3d-films">制作说明</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://satsuki-c6s.github.io/ai-3d-films/taki-sol62.html"><img src="https://raw.githubusercontent.com/satsuki-c6s/ai-3d-films/c5541468e26f1a96e2b170023e7fa6b23e43d041/images/taki-sol62.jpg" alt="戴斗笠的人面对瀑布，身旁是红叶" width="300"></a><br><b>瀑布下的剑客</b><br><sub>satsuki-c6s · Sol 6.2 High · 作者自述</sub><br>剑客在瀑布前静坐。在这段 50 秒的短片里，跟着一片枫叶穿过水雾。<br><a href="https://satsuki-c6s.github.io/ai-3d-films/taki-sol62.html">在线体验</a> · <a href="https://github.com/satsuki-c6s/ai-3d-films/blob/main/taki-sol62.html">源码</a> · <a href="https://github.com/satsuki-c6s/ai-3d-films">制作说明</a></td>
<td width="50%" valign="top"><a href="https://dmoliveira.github.io/renderfolio/?detail=178/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/4cbbdce5c3af53df9cdae4529465afd1b4d2bd66/public/runs/178/sol/01/preview.jpg" alt="六根木条咬合成的木锁" width="300"></a><br><b>六木锁</b><br><sub>dmoliveira · Sol 6.2 xhigh · 作者自述</sub><br>转动木锁，找出作为锁钥的枫木条。抽出它，再逐一拆下其余木条。<br><a href="https://dmoliveira.github.io/renderfolio/?detail=178/sol/01">在线体验</a> · <a href="https://github.com/dmoliveira/renderfolio/tree/main/public/runs/178/sol/01">源码与运行记录</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://dmoliveira.github.io/renderfolio/?detail=200/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/4cbbdce5c3af53df9cdae4529465afd1b4d2bd66/public/runs/200/sol/01/preview.jpg" alt="撑开的绿伞和伞面下的骨架" width="300"></a><br><b>折叠伞</b><br><sub>dmoliveira · Sol 6.2 xhigh · 作者自述</sub><br>从伞下往上看，拖动滑块，观察伞骨怎样向中杆收拢。<br><a href="https://dmoliveira.github.io/renderfolio/?detail=200/sol/01">在线体验</a> · <a href="https://github.com/dmoliveira/renderfolio/tree/main/public/runs/200/sol/01">源码与运行记录</a></td>
<td width="50%" valign="top"><a href="https://dmoliveira.github.io/renderfolio/?detail=202/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/4cbbdce5c3af53df9cdae4529465afd1b4d2bd66/public/runs/202/sol/01/preview.jpg" alt="连杆连接着活塞和绿色飞轮" width="300"></a><br><b>微型蒸汽机</b><br><sub>dmoliveira · Sol 6.2 xhigh · 作者自述</sub><br>暂停飞轮，拖动滑块让曲柄转一圈，看看活塞在哪两个位置换向。<br><a href="https://dmoliveira.github.io/renderfolio/?detail=202/sol/01">在线体验</a> · <a href="https://github.com/dmoliveira/renderfolio/tree/main/public/runs/202/sol/01">源码与运行记录</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://dmoliveira.github.io/renderfolio/?detail=294/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/294/sol/01/preview.jpg" alt="钟楼间的大齿轮和一旁的小机械师" width="300"></a><br><b>齿轮城 Brasshaven</b><br><sub>dmoliveira · Sol 6.2 xhigh · 作者自述</sub><br>从检修口搭上转动的大齿轮，去对面的工坊。<br><a href="https://dmoliveira.github.io/renderfolio/?detail=294/sol/01">在线体验</a> · <a href="https://github.com/dmoliveira/renderfolio/tree/main/public/runs/294/sol/01">源码与运行记录</a></td>
<td width="50%" valign="top"><a href="https://dmoliveira.github.io/renderfolio/?detail=299/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/299/sol/01/preview.jpg" alt="停靠在微缩山间车站的红色列车" width="300"></a><br><b>阿尔卑斯模型铁路</b><br><sub>dmoliveira · Sol 6.2 xhigh · 作者自述</sub><br>先从桌边看小火车绕山行驶，快进站时再切到车内视角。<br><a href="https://dmoliveira.github.io/renderfolio/?detail=299/sol/01">在线体验</a> · <a href="https://github.com/dmoliveira/renderfolio/tree/main/public/runs/299/sol/01">源码与运行记录</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://dmoliveira.github.io/renderfolio/?detail=296/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/296/sol/01/preview.jpg" alt="穿过松林山谷的蓝色溪流" width="300"></a><br><b>从山泉到河口</b><br><sub>dmoliveira · Sol 6.2 xhigh · 作者自述</sub><br>从山泉顺流而下，一直走到河口。再逆流而上，回到农田上游的急流。<br><a href="https://dmoliveira.github.io/renderfolio/?detail=296/sol/01">在线体验</a> · <a href="https://github.com/dmoliveira/renderfolio/tree/main/public/runs/296/sol/01">源码与运行记录</a></td>
<td width="50%" valign="top"><a href="https://dmoliveira.github.io/renderfolio/?detail=303/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/303/sol/01/preview.jpg" alt="木桌上的玻璃瓶和瓶里亮着灯的房屋" width="300"></a><br><b>瓶中小城</b><br><sub>dmoliveira · Sol 6.2 xhigh · 作者自述</sub><br>绕着怀表旁的玻璃瓶转一圈，再穿过瓶壁，走进里面的小城。<br><a href="https://dmoliveira.github.io/renderfolio/?detail=303/sol/01">在线体验</a> · <a href="https://github.com/dmoliveira/renderfolio/tree/main/public/runs/303/sol/01">源码与运行记录</a></td>
</tr>
</table>

还有两款可交互作品，一款来自 Astra 的发布前测试，另一款由 Sol 和 Fable 共同制作。[雪国邮局和地毯赛车](COMMUNITY.zh-CN.md#可交互作品)

## 创意编程

<a href="https://learn.chatgpt.com/guides/svg-3d-design#creating-vector-illustrations-for-the-web"><img src="https://learn.chatgpt.com/images/codex/svg-3d-design/tide-pool.webp" alt="GPT-6.2 Astra 创作的潮池木刻 SVG 对照" width="330"></a>
<a href="https://x.com/SahilPanhotra/status/2119461852426219747"><img src="https://pbs.twimg.com/tweet_video_thumb/HWnXS5UasAA-ZuN.jpg" alt="GPT-6.2 Sol 月下像素小镇" width="234"></a>

[潮池木刻 · Astra 6.2](https://learn.chatgpt.com/guides/svg-3d-design#creating-vector-illustrations-for-the-web) · [月下像素小镇 · Sol 6.2，作者自述](https://x.com/SahilPanhotra/status/2119461852426219747)

| 作品 | 模型 | 可以看什么 |
| --- | --- | --- |
| 潮池木刻 | Astra · 官方 | 同一题目做了两份可编辑 SVG，其中一份使用参考图和设计技能。[直接生成](https://cdn.openai.com/devhub/docs/codex/svg-3d-design/tide-pool-without-skill.svg) · [参考图版本](https://cdn.openai.com/devhub/docs/codex/svg-3d-design/tide-pool-with-skill.svg) · [制作说明](https://learn.chatgpt.com/guides/svg-3d-design#creating-vector-illustrations-for-the-web) |
| 从风暴到日出 | Astra · 官方 | 用 JavaScript 改变风速和日光，让 SVG 里的浪高、白沫与色调一起变化。[动画和制作说明](https://learn.chatgpt.com/guides/svg-3d-design#animating-svg-curves-and-colors-with-code) |
| 飞蛾图鉴图标 | Astra · 官方 | 同一套 SVG 路径，换色后适配深浅主题，并在应用商店和小尺寸桌面图标上预览。[设计过程](https://learn.chatgpt.com/guides/svg-3d-design#designing-app-icons-for-light-and-dark-mode) |
| Vanitas, Rendered · 阿江 | Astra · 作者报告，发布前作品 | 用自行编写的路径追踪器渲染静物。[提示词和迭代图](https://ajiang.me/en/toolbox/video-426-astra/#vanitas) |
| Conchae Pelagicae · 阿江 | Astra · 作者报告，发布前作品 | 先为虚构贝壳建立 3D 模型，再转换成铜版画风格的线条。[提示词和迭代图](https://ajiang.me/en/toolbox/video-426-astra/#planche) |
| 夜车纸雕灯箱 · 阿江 | Astra · 作者报告，发布前作品 | 用代码渲染分层剪影与柔和阴影，呈现纸雕灯箱。[提示词和迭代图](https://ajiang.me/en/toolbox/video-426-astra/#train) |
| 昼夜城市 · AI/ML API | Astra · 作者报告 | 带车流和昼夜切换的 2D 动画城市。文章提供预览与 HTML 下载；Fable 对照使用了不同客户端。[作者对照文章](https://aimlapi.com/blog/gpt-6-2-astra-vs-claude-fable-5-2) |
| The Mossbound Giant · Deathdadev | Astra Max · 作者自述 | 用代码绘制的 42 秒动画短片，可按章节跳转，配有合成音轨。作者公开了 Arena 记录，并注明后续修复了字体和视频资源。[观看](https://Deathdadev.github.io/mossbound-giant/) · [源码与来源说明](https://github.com/Deathdadev/mossbound-giant)。未找到项目自身的复用许可。 |
| Signal Almanac: Second Light · @notjazii | Astra 6.2 · 作者报告 | 用 Canvas 绘制的 50 秒像素短片，配有合成音轨，可选择场景、拖动时间轴。[在线 HTML](https://tests.jazii.dev/tests/gpt-6-2-astra-second-light/) · [作者 11 月 19 日测试](https://tests.jazii.dev/)。 |
| Stillpoint · @notjazii | Sol 6.2 · 作者报告 | 静止等待场景展开，再画出并放开一道光。[交互短片](https://tests.jazii.dev/tests/gpt-6-2-sol-stillpoint/) · [作者 11 月 18 日测试与提示词](https://tests.jazii.dev/)。 |
| 动势图鉴 · Qi Chen | GitHub Copilot 中的 Sol 6.2 · 作者报告 | 四段可控制播放进度的代码动画。拖动时间轴，看纸艺山谷折叠、展开，或看 Canvas 2D 绘制的灯笼倒影掠过雨夜街道。[交互作品与制作说明](https://turbo998.github.io/generative-visual-lab/demos/gpt-62-motion/index.en.html) |
| 2 号绘图仪 · Shuryne | Astra 6.2 Max · 作者报告 | 看蓝色圆珠笔一层层画出山峦。右侧清单记录每层的笔画数和笔尖移动距离。[在线体验](https://html-toys.shuryne.com/works/plotter-2/gpt-6.2-astra-max.html) · [HTML 源码](https://github.com/Shuryne/html-toys/blob/main/public/works/plotter-2/gpt-6.2-astra-max.html) · [作者的模型记录](https://github.com/Shuryne/html-toys/blob/7ca785c65cb946c46576cef7d71d24ae9a058a56/public/assets/toys.js#L250-L256) |
| 万花尺工作室 · Shuryne | Astra 6.2 Max · 作者报告 | 调整内外齿轮的齿数和笔孔位置，画出一圈花纹，再换种墨色叠画。[在线体验](https://html-toys.shuryne.com/works/spirograph-studio/gpt-6.2-astra-max.html) · [HTML 源码](https://github.com/Shuryne/html-toys/blob/main/public/works/spirograph-studio/gpt-6.2-astra-max.html) · [作者的模型记录](https://github.com/Shuryne/html-toys/blob/7ca785c65cb946c46576cef7d71d24ae9a058a56/public/assets/toys.js#L388-L394) |
| 冒险者行走动画（Astra） · geirsagberg | Astra 6.2 · 作者报告 | Astra 把身体、四肢和背包拆成可复用的部件，拼出八帧 32×32 像素的行走动作。[像素数据与代码](https://github.com/geirsagberg/pixel-sprite-model-comparison/tree/main/astra) · [同题提示词](https://github.com/geirsagberg/pixel-sprite-model-comparison) |
| 冒险者行走动画（Sol） · geirsagberg | Sol 6.2 · 作者报告 | 同一份要求下，Sol 逐帧写出完整的 32×32 像素网格，六帧连成一个步态循环。[像素数据与代码](https://github.com/geirsagberg/pixel-sprite-model-comparison/tree/main/sol) · [同题提示词](https://github.com/geirsagberg/pixel-sprite-model-comparison) |
| ASCII Extruder · saeedghsh | Sol 6.2 · 作者报告 | 给 SVG 或 PNG 图案加上厚度，看它以字符画的形式旋转。可拖动滑块查看任意角度，或导出 GIF。[在线体验](https://saeed.im/ascii_animator/) · [源码](https://github.com/saeedghsh/ascii_animator) |
| 阿阁 · 画外来物 · GENTEI30 | Sol 6.2 High · 作者自述 | 在 Canvas 绘制的青绿山水长卷里寻找十件未来器物。走近后点击无人机，镜头就会跟着它升空。[在线体验](https://gentei30.github.io/ageyiwen-hd2d/) · [提示词与源码](https://github.com/GENTEI30/ageyiwen-hd2d) |
| 一个模型的剖面 · Typelin | Sol 6.2 · 作者自述 | 这份模型自画像使用繁体中文。切换五档推理强度，就能对照每一档的得分和每题用时。[在线体验](https://arena.typelin.me/works/gpt-6-2-sol/) · [源码](https://github.com/Typelin/typlin-arena/tree/main/works-src/gpt-6-2-sol) |
| 龙的一口气 · nyliuziji-web | Astra 6.2 · 作者自述 | 龙从甲骨刻痕中游出，穿过潮州巷子，飞进像素港。公开的浏览器版为无声版，每个镜头都有独立的绘制代码。 [离线源码与正片说明](https://github.com/nyliuziji-web/dragon-one-breath) |
| 白昼暗房 · Hjay1101 | 混合流程 · Astra 6.2 + ImageGen · 作者自述 | 在梦境底片上涂抹琥珀色和青色的光，让暗处的细节显现出来。 [在线体验](https://hjay1101.github.io/ai-creativity-gallery/experiments/EXP-007-daylight-darkroom/) · [源码与提示词](https://github.com/Hjay1101/ai-creativity-gallery/tree/main/experiments/EXP-007-daylight-darkroom) · [插图来源](https://github.com/Hjay1101/ai-creativity-gallery/blob/main/experiments/EXP-007-daylight-darkroom/THIRD_PARTY_NOTICES.md) |
| 鲸落以前 · Hjay1101 | 混合流程 · Astra 6.2 + ImageGen · 作者自述 | 在鲸背的海图上选一处登岸，拖动风车机关唤起风。 [在线体验](https://hjay1101.github.io/ai-creativity-gallery/experiments/EXP-008-before-whale-fall/) · [源码与提示词](https://github.com/Hjay1101/ai-creativity-gallery/tree/main/experiments/EXP-008-before-whale-fall) · [插图来源](https://github.com/Hjay1101/ai-creativity-gallery/blob/main/experiments/EXP-008-before-whale-fall/THIRD_PARTY_NOTICES.md) |
| 多出的一秒 · alesha-pro | Astra 6.2 xhigh · 作者自述 | 拖动这部 Canvas 2D 短片的进度条，找出车站时钟、蒸汽和飞蛾同时静止的瞬间。 [在线体验](https://bench-portal.pages.dev/games/extra-second-2d/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/extra-second-2d) |
| 一段航程，四种画风 · alesha-pro | Astra 6.2 xhigh · 作者自述 | 在纸飞机飞过山谷时拖动分隔线，对照水粉、运动矢量、霓虹和黏土四种效果。 [在线体验](https://bench-portal.pages.dev/games/four-engine-paper-plane-split/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/four-engine-paper-plane-split) |
| 油纸影戏 · alesha-pro | Astra 6.2 xhigh · 作者自述 | 旅人把火种借给纸鹤，关节分明的龙影掠过灯光映亮的纸幕。这是一段 Canvas 2D 循环动画。 [在线体验](https://bench-portal.pages.dev/games/ink-and-lantern-shadow-theater/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/ink-and-lantern-shadow-theater) |
| 水墨龙虎斗 · alesha-pro | Astra 6.2 xhigh · 作者自述 | 笔下的墨迹从卷轴上跃起，化作一虎一龙，交锋后又落回纸面，合成一幅圆形水墨画。 [在线体验](https://bench-portal.pages.dev/games/living-ink-calligraphy-battle/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/living-ink-calligraphy-battle) |
| SVG 孔雀 · Peter Gostev | Astra 6.2 · 作者自述 | 从录屏里可以看清 SVG 孔雀冠羽上的细密线条。 [观看录屏](https://x.com/petergostev/status/2122816629402910859) |
| 世界时钟 · Astra · christopherrbrown3 | Astra 6.2 · 作者自述 | 给城市时钟选一块 SVG 表盘，放大观察指针走动。两版使用同一份含 62 款钟表的清单。 [在线体验](https://worldclock.christopherbrown.ai/versions/gpt-6.2-astra.html) · [源码与说明](https://github.com/christopherrbrown3/world-clock) |
| 世界时钟 · Sol · christopherrbrown3 | Sol 6.2 · 作者自述 | 打开 Sol 版的同一套藏品，按类型筛选，给城市时钟换一块表盘。 [在线体验](https://worldclock.christopherbrown.ai/versions/gpt-6.2-sol.html) · [源码与说明](https://github.com/christopherrbrown3/world-clock) |
| 午夜打字机 · alesha-pro | Astra 6.2 xhigh · 作者自述 | 在这段 45 秒的 Canvas 动画里，刚打出的字从纸上飘起来，变成燕子、蒸汽火车和纸船。 [在线体验](https://bench-portal.pages.dev/games/clockwork-celestial-typewriter/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/clockwork-celestial-typewriter) |
| 运河上空的纸鲸 · alesha-pro | Astra 6.2 xhigh · 作者自述 | 孩子把纸船放进运河。纸船展开，变成一头游过屋顶的鲸，最后化作金色的雪。 [在线体验](https://bench-portal.pages.dev/games/paper-whale-canal/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/paper-whale-canal) |
| 湿纸水彩 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 点击纸面滴下颜料，看颜色沿着纸纹晕开，在边缘交叠。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=158/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/158/sol/01) |
| 折纸字母 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 输入一个英文单词，看纸条折成一个个字母，也可以切换到整张字母表。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=144/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/144/sol/01) |
| 威尼斯的黄昏 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 贡多拉驶过里亚托桥，船尾的涟漪揉碎了水里的倒影。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=010/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/010/sol/01) |
| 马丘比丘的晨光 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 晨光掠过层层剪纸拼成的梯田，山影也随之移动。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=012/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/012/sol/01) |
| 岬角余光 · Shuryne | Astra 6.2 Max · 作者自述 | 短短 25 秒，灯塔的草图就变成了一幅海上风暴的油画。灯塔的光束扫过一层层浪尖。 [在线体验](https://html-toys.shuryne.com/works/lighthouse-painting/gpt-6.2-astra-max.html) · [源码](https://github.com/Shuryne/html-toys/blob/main/public/works/lighthouse-painting/gpt-6.2-astra-max.html) · [模型出处](https://github.com/Shuryne/html-toys/blob/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/assets/toys.js#L204-L210) |
| 潮汐温室 · Shuryne | Astra 6.2 Max · 作者自述 | 沿像素海港横向漫游，看船只驶过玻璃穹顶。三幅预绘图层呈现从黎明到入夜的光影变化。 [在线体验](https://html-toys.shuryne.com/works/solarpunk-city/gpt-6.2-astra-max.html) · [源码](https://github.com/Shuryne/html-toys/blob/main/public/works/solarpunk-city/gpt-6.2-astra-max.html) · [模型出处](https://github.com/Shuryne/html-toys/blob/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/assets/toys.js#L342-L348) |
| Pelican Promenade · liwang2013 | Astra 6.2 · 作者自述 | 在这段 Canvas 动画里，把慢行切换成冲刺，看戴水手帽的鹈鹕沿海岸加速骑行。 [在线体验](https://liwang2013.github.io/pelican-bicycle/gpt-6.2-astra.html) · [源码](https://github.com/liwang2013/pelican-bicycle/blob/main/gpt-6.2-astra.html) · [模型出处](https://github.com/liwang2013/pelican-bicycle) |
| Pelican on Wheels · liwang2013 | Sol 6.2 · 作者自述 | 同样是画鹈鹕骑车，Sol 还给 Canvas 动画加了里程表。途中可以切到雨天，也可以按响车铃。 [在线体验](https://liwang2013.github.io/pelican-bicycle/gpt-6.2-sol.html) · [源码](https://github.com/liwang2013/pelican-bicycle/blob/main/gpt-6.2-sol.html) · [模型出处](https://github.com/liwang2013/pelican-bicycle) |
| 河流转弯处 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 移动指针，层层剪纸错开，露出河湾边的鹿。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=128/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/128/sol/01) |
| 雪岭山口 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 雪花落在木刻风景里，一条小路从村庄蜿蜒通向山顶。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=131/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/131/sol/01) |
| 穿环 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 一条织带穿过六枚浮动的金环。暂停画面，沿着金边看织带如何前后穿插。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=161/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/161/sol/01) |
| 一间房，四段人生 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 切换四个年份，看同一间屋子从画室变成听广播的客厅、摆满唱片的收藏室，最后成了婴儿房。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=167/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/167/sol/01) |
| 园丁的秘密 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 园丁提壶给玫瑰浇水，墙上的影子却张开剪刀，对准了花茎。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=168/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/168/sol/01) |
| 给你一个橙子 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 从孩子的视角望去，柜台两边的果篮高高堆起。一只小手伸向柜台上的橙子。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=127/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/127/sol/01) |
| 归来 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 一只狐狸捧着雏菊在站台等车。六格动画没用一句对白，讲完了一场重逢。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=164/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/164/sol/01) |
| 五次潮汐 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 第一天，海水冲来一只罗盘。在五天之间切换，从潮水留下的物件里拼出一艘船的故事。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=166/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/166/sol/01) |
| 最后一个脚印 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 脚印在结冰的湖心戛然而止。沿时间往回走，看看冰面上的红绸从何而来。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=173/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/173/sol/01) |
| 豌豆图谱 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 隐藏植物图谱上的标注，对照豆荚里的豌豆、放大的种子和种子纵切面。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=132/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/132/sol/01) |
| 铁皮机器人 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 这个纸偶是从机器人原画中裁出来的。拖动关节就能给它摆姿势。慢放挥手动作，看看手臂绕着哪里转。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=357/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/357/sol/01) |
| 四色试印 Inkproof · dmoliveira | Sol 6.2 xhigh · 作者自述 | 为日落水彩画选好四种油墨，再切换抖动效果，看看天空的渐变有什么不同。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=359/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/359/sol/01) |
| 水彩河谷 Riverlight · dmoliveira | Sol 6.2 xhigh · 作者自述 | 同一幅水彩画里，河流、树林和远山以不同速度移动。拖动分界线，对照原画看景深变化。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=370/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/370/sol/01) |
| 门廊镂空模板 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 把门廊照片转成黑白镂空模板，标出会掉落的小块，再加宽连接它们的纸条。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=368/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/368/sol/01) |
| 纹饰修复 · dmoliveira | Sol 6.2 xhigh · 作者自述 | 挪动残缺花饰的对称轴，让镜像补出的花瓣在接缝处对齐。 [在线体验](https://dmoliveira.github.io/renderfolio/?detail=373/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/373/sol/01) |

<a href="https://dmoliveira.github.io/renderfolio/?detail=357/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/357/sol/01/preview.jpg" alt="方格纸上标出关节的红色机器人" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=359/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/359/sol/01/preview.jpg" alt="黄昏河景的水彩原画与四色样张" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=370/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/370/sol/01/preview.jpg" alt="分屏对照水彩河谷的原画与分层效果" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=368/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/368/sol/01/preview.jpg" alt="雕花木门和对应的黑白镂空图" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=373/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/373/sol/01/preview.jpg" alt="半幅金色花饰与补全后的圆形图案" width="295"></a>

<a href="https://dmoliveira.github.io/renderfolio/?detail=127/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/4cbbdce5c3af53df9cdae4529465afd1b4d2bd66/public/runs/127/sol/01/preview.jpg" alt="条纹遮阳篷下，孩子从两只果篮之间伸出手" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=164/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/4cbbdce5c3af53df9cdae4529465afd1b4d2bd66/public/runs/164/sol/01/preview.jpg" alt="六格漫画里在车站重逢的两只狐狸" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=166/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/4cbbdce5c3af53df9cdae4529465afd1b4d2bd66/public/runs/166/sol/01/preview.jpg" alt="浪花边的黄铜罗盘" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=173/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/4cbbdce5c3af53df9cdae4529465afd1b4d2bd66/public/runs/173/sol/01/preview.jpg" alt="灯塔光束下，冰封的湖面上留着一串靴印" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=132/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/4cbbdce5c3af53df9cdae4529465afd1b4d2bd66/public/runs/132/sol/01/preview.jpg" alt="剖开的豆荚和种子纵切面" width="295"></a>

<a href="https://dmoliveira.github.io/renderfolio/?detail=128/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/8338c73df634eb5cd609089109be9c72fe3b0f3c/public/runs/128/sol/01/preview.jpg" alt="剪纸森林里，鹿站在夕阳映照的河湾旁" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=131/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/8338c73df634eb5cd609089109be9c72fe3b0f3c/public/runs/131/sol/01/preview.jpg" alt="深蓝色松林、雪中木屋和一轮红日" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=161/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/8338c73df634eb5cd609089109be9c72fe3b0f3c/public/runs/161/sol/01/preview.jpg" alt="穿过金环的红色织带" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=167/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/8338c73df634eb5cd609089109be9c72fe3b0f3c/public/runs/167/sol/01/preview.jpg" alt="窗边画架上的向日葵静物画" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=168/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/8338c73df634eb5cd609089109be9c72fe3b0f3c/public/runs/168/sol/01/preview.jpg" alt="手持水壶的园丁和举着剪刀的影子" width="295"></a>

<a href="https://html-toys.shuryne.com/works/lighthouse-painting/gpt-6.2-astra-max.html"><img src="https://raw.githubusercontent.com/Shuryne/html-toys/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/covers/lighthouse-painting/gpt-6.2-astra-max-576.webp" alt="暮色中灯塔下翻卷的海浪" width="295"></a>
<a href="https://html-toys.shuryne.com/works/solarpunk-city/gpt-6.2-astra-max.html"><img src="https://raw.githubusercontent.com/Shuryne/html-toys/f3bed07e3b8e271f4ce8631fe886bf446d4250a6/public/covers/solarpunk-city/gpt-6.2-astra-max-576.webp" alt="阳光下的港口、玻璃穹顶与飞艇" width="295"></a>

<a href="https://liwang2013.github.io/pelican-bicycle/gpt-6.2-astra.html"><img src="https://raw.githubusercontent.com/liwang2013/pelican-bicycle/main/screenshots/gpt-6.2-astra.png" alt="戴水手帽的鹈鹕骑车驶向灯塔" width="295"></a>
<a href="https://liwang2013.github.io/pelican-bicycle/gpt-6.2-sol.html"><img src="https://raw.githubusercontent.com/liwang2013/pelican-bicycle/main/screenshots/gpt-6.2-sol.png" alt="骑车的鹈鹕、速度表和天气选项" width="295"></a>

<a href="https://bench-portal.pages.dev/games/clockwork-celestial-typewriter/"><img src="https://bench-portal.pages.dev/games/clockwork-celestial-typewriter/cover.webp" alt="阁楼里睡在打字机旁的猫" width="224"></a>
<a href="https://bench-portal.pages.dev/games/paper-whale-canal/"><img src="https://bench-portal.pages.dev/games/paper-whale-canal/cover.webp" alt="月光下飞过运河的折纸鲸" width="224"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=158/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/60a03f2ea503ad87d631a9b28c14403e06e1153a/public/runs/158/sol/01/preview.jpg" alt="粗纹纸上晕开的蓝色和红色水彩" width="224"></a>

<a href="https://dmoliveira.github.io/renderfolio/?detail=144/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/60a03f2ea503ad87d631a9b28c14403e06e1153a/public/runs/144/sol/01/preview.jpg" alt="红色纸条折出的 FOLD" width="224"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=010/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/60a03f2ea503ad87d631a9b28c14403e06e1153a/public/runs/010/sol/01/preview.jpg" alt="夕阳下的贡多拉与里亚托桥" width="224"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=012/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/60a03f2ea503ad87d631a9b28c14403e06e1153a/public/runs/012/sol/01/preview.jpg" alt="日出时层层叠叠的剪纸山峦与梯田" width="224"></a>

<a href="https://bench-portal.pages.dev/games/extra-second-2d/"><img src="https://bench-portal.pages.dev/games/extra-second-2d/cover.webp" alt="车站月台上的旅客和红气球" width="224"></a>
<a href="https://bench-portal.pages.dev/games/four-engine-paper-plane-split/"><img src="https://bench-portal.pages.dev/games/four-engine-paper-plane-split/cover.webp" alt="同一座山谷和纸飞机的四种画法" width="224"></a>
<a href="https://x.com/petergostev/status/2122816629402910859"><img src="https://pbs.twimg.com/amplify_video_thumb/2122816508992565249/img/tPHg84D8Bqzst-DS.jpg" alt="蓝孔雀与冠羽特写" width="224"></a>

<a href="https://bench-portal.pages.dev/games/ink-and-lantern-shadow-theater/"><img src="https://bench-portal.pages.dev/games/ink-and-lantern-shadow-theater/cover.webp" alt="拱桥上方的龙形皮影" width="224"></a>
<a href="https://bench-portal.pages.dev/games/living-ink-calligraphy-battle/"><img src="https://bench-portal.pages.dev/games/living-ink-calligraphy-battle/cover.webp" alt="卷轴上对峙的墨龙和老虎" width="224"></a>

<a href="https://worldclock.christopherbrown.ai/versions/gpt-6.2-astra.html"><img src="https://raw.githubusercontent.com/christopherrbrown3/world-clock/main/docs/assets/gpt-6.2-astra-inspection.webp" alt="Astra 版 SVG 腕表细节视图" width="320"></a>
<a href="https://worldclock.christopherbrown.ai/versions/gpt-6.2-sol.html"><img src="https://raw.githubusercontent.com/christopherrbrown3/world-clock/main/docs/assets/gpt-6.2-sol-inspection.webp" alt="Sol 版 SVG 腕表细节视图" width="320"></a>

<a href="https://hjay1101.github.io/ai-creativity-gallery/experiments/EXP-007-daylight-darkroom/"><img src="https://raw.githubusercontent.com/Hjay1101/ai-creativity-gallery/e34fc17e2e00442405be0b63a7a7fe0a2e545f18/experiments/EXP-007-daylight-darkroom/preview.webp" alt="《白昼暗房》中月光下的铁路" width="315"></a>
<a href="https://hjay1101.github.io/ai-creativity-gallery/experiments/EXP-008-before-whale-fall/"><img src="https://raw.githubusercontent.com/Hjay1101/ai-creativity-gallery/e34fc17e2e00442405be0b63a7a7fe0a2e545f18/experiments/EXP-008-before-whale-fall/preview.webp" alt="《鲸落以前》山坡上的风车" width="315"></a>

<a href="https://gentei30.github.io/ageyiwen-hd2d/"><img src="https://raw.githubusercontent.com/GENTEI30/ageyiwen-hd2d/bde967473cfe0f3277472a71028ca6732f856dae/%E4%B8%BB%E8%A7%92%E5%9B%9B%E6%96%B9%E8%A1%8C%E8%B5%B0%E5%9B%BE.png" alt="《阿阁 · 画外来物》仓库中的主角四向行走图" width="145"></a>
<a href="https://arena.typelin.me/works/gpt-6-2-sol/"><img src="https://raw.githubusercontent.com/Typelin/typlin-arena/05518b2295329ab9086144609ca959abc79f3a21/public/shots/mini/gpt-6-2-sol.webp" alt="Sol 交互自画像封面上的红色光圈" width="320"></a>

<a href="https://github.com/geirsagberg/pixel-sprite-model-comparison/tree/main/astra"><img src="https://raw.githubusercontent.com/geirsagberg/pixel-sprite-model-comparison/d37fb23bee75c056168b85aa7f134b242be01003/astra/walk.gif" alt="Astra 的八帧绿帽冒险者" width="128"></a>
<a href="https://github.com/geirsagberg/pixel-sprite-model-comparison/tree/main/sol"><img src="https://raw.githubusercontent.com/geirsagberg/pixel-sprite-model-comparison/d37fb23bee75c056168b85aa7f134b242be01003/sol/walk.gif" alt="Sol 的六帧黄帽冒险者" width="128"></a>

两段动画都由模型直接编写像素数据。Astra 画的冒险者戴着绿帽子，Sol 画的戴着黄帽子。

阿江将前三件作品的制作日期记为 11 月 11–12 日，早于正式发布，并称未调用图像模型。以下图片来自创作者的实际输出：

<a href="https://ajiang.me/en/toolbox/video-426-astra/#vanitas"><img src="https://ajiang.me/_astro/vanitas.BeYicIc0.webp" alt="Vanitas, Rendered：酒杯、柠檬、牡蛎与怀表" width="160"></a>
<a href="https://ajiang.me/en/toolbox/video-426-astra/#planche"><img src="https://ajiang.me/_astro/planche-xiv.6IrQU_mf.webp" alt="Conchae Pelagicae：铜版画风格的三枚虚构贝壳" width="160"></a>
<a href="https://ajiang.me/en/toolbox/video-426-astra/#train"><img src="https://ajiang.me/_astro/night-train.BIf-HctJ.webp" alt="夜车：用代码渲染的分层纸雕灯箱" width="240"></a>
<a href="https://aimlapi.com/blog/gpt-6-2-astra-vs-claude-fable-5-2"><img src="https://cdn.prod.website-files.com/65b8f36fa600366bc7cf9a67/6afcd933ccd11fb0245e2a85_gpt62-astra-city-test-1200.webp" alt="Astra 的 2D 动画城市，窗户亮灯、车辆通行" width="240"></a>

<a href="https://Deathdadev.github.io/mossbound-giant/"><img src="https://raw.githubusercontent.com/Deathdadev/mossbound-giant/main/verification/lighting.jpg" alt="代码绘制的森林与苔藓巨人" width="330"></a>

<a href="https://tests.jazii.dev/tests/gpt-6-2-astra-second-light/"><img src="https://tests.jazii.dev/tests/gpt-6-2-astra-second-light/card-poster.jpg" alt="Signal Almanac：像素灯塔与小船，下方为播放时间轴" width="330"></a>
<a href="https://tests.jazii.dev/tests/gpt-6-2-sol-stillpoint/"><img src="https://tests.jazii.dev/tests/gpt-6-2-sol-stillpoint/card-poster.jpg" alt="Stillpoint：金色和青色飘带围绕发光中心" width="330"></a>
<a href="https://turbo998.github.io/generative-visual-lab/demos/gpt-62-motion/index.en.html"><img src="https://turbo998.github.io/generative-visual-lab/demos/gpt-62-motion/media/pixel-city.webp" alt="《动势图鉴》中的雨夜街道，橙黄色灯光映在紫色路面上" width="330"></a>

<a href="https://html-toys.shuryne.com/works/plotter-2/gpt-6.2-astra-max.html"><img src="https://raw.githubusercontent.com/Shuryne/html-toys/7ca785c65cb946c46576cef7d71d24ae9a058a56/public/covers/plotter-2/gpt-6.2-astra-max-576.webp" alt="绘图仪上的蓝色山景和右侧的分层清单" width="330"></a>
<a href="https://html-toys.shuryne.com/works/spirograph-studio/gpt-6.2-astra-max.html"><img src="https://raw.githubusercontent.com/Shuryne/html-toys/7ca785c65cb946c46576cef7d71d24ae9a058a56/public/covers/spirograph-studio/gpt-6.2-astra-max-576.webp" alt="Orbis 绘图盘上叠画的花纹，右侧可调齿数和墨色" width="330"></a>

对照《[末班渡轮](COMMUNITY.zh-CN.md#oneshot-visuals)》的两版 SVG 动画，看短短 12 秒里水面上的光影如何变化。

还可以看骑 BMX 的杂技狮子和用 SVG 绘制的肖像。[社区插画、动画与设计](COMMUNITY.zh-CN.md#插画动画与设计)

还可以对照[两份鹈鹕骑车 SVG 动画](COMMUNITY.zh-CN.md#发布后案例)：在 Codex 中用同一提示词分别交给 Astra 和 Sol，两个版本都提供公开 HTML 源码与托管网页。

[社区作品集](COMMUNITY.zh-CN.md#发布后案例)还收录了两段循环 SVG 动画。Astra 画的仓鼠正在卧推葵花籽，Sol 画的章鱼用七条腕足弹琴，另一条踩踏板。

## 公开源码

| 作品 | 看点 | 访问与来源 |
| --- | --- | --- |
| The Kite That Pulled the Sky | Canvas 画出风筝扯开乌云的过程，配乐由 Web Audio 合成。 | 发布前作品，作者标注 Astra。可本地运行，未找到复用许可证。[源码](https://github.com/PankajKumardev/The-Kite-That-Pulled-the-Sky) · [作者原帖](https://x.com/pankajkumar_dev/status/2117948791496032542) |
| Ruby Kart | 同人卡丁车游戏，有多条赛道、多种模式和离线 HTML。 | Astra，作者称使用发布前的测试路由。原创代码按 MIT 授权，内嵌的第三方素材另计。作者说明在线版需要 GPT 账号。[仓库](https://github.com/vvvvvvvvvashhh/ruby-kart) · [试玩](https://ruby-kart-eight-circuits.vvvvvvvvvashhh.chatgpt.site/) |
| 果冻实验室 · 亚里 | 彩虹果冻玩具，提供戳、拉扯、切开、扎钉子和加热的操作。 | 作者称使用 Sol xhigh。[公开源码](https://github.com/Yari-tuber/gpt62-vs-opus55-tests/tree/main/02_彩虹果冻/gpt-6.2-sol) · [共同提示词、其他模型版本与方法](https://github.com/Yari-tuber/gpt62-vs-opus55-tests)。MIT 许可。作者使用订阅，按 API 单价折算成本，所列金额并非实际 API 账单。 |
| 飞龙飞行模拟 · zhzh2001 | 一款可玩的 C++20 飞行与战斗游戏。项目混合使用 Claude、Codex 和 Hunyuan 3D；有日期的项目记录具体说明 Astra 6.2 在 Codex 中参与了生物骨架绑定与修复。 | 作者记录的混合流程。[项目与渲染片段](https://github.com/zhzh2001/dragon) · [Astra 模型生成记录](https://github.com/zhzh2001/dragon/blob/main/docs/MODEL_GENERATION.md)。仓库说明飞龙模型由 Hunyuan 3D 生成；Astra 负责部分骨架绑定和修复，并非整款游戏。 |
| Serra do Lume · ViktorKav | 驾驶一辆车顶绑着梯子的 Fiat Uno。一个 HTML 文件通过 WebGPU 生成赛车和场景。 | Astra 6.2 Ultra，作者报告。11 月 17 日的测试与 Fable、Opus 版本使用同一提示词。作者记录了 19 轮画面审查和后续的浏览器兼容性修复，按 API 单价估算这次运行花费 371.02 美元。采用 PolyForm Noncommercial 1.0.0 许可。[试玩](https://viktorkav.com.br/apoio/uno-com-escada/astra/) · [源码与共同提示词](https://github.com/viktorkav/uno-com-escada) · [运行记录](https://github.com/viktorkav/uno-com-escada/blob/main/astra/PROCESSO.md) |
| 溪畔林居 · Ma-Jt | 在单个 HTML 文件里浏览林间小屋、独木桥和茶亭。 | 混合流程，作者自述。作者根据留存的源码和修改记录还原了 [Sol 6.2 联网初版](https://github.com/Ma-Jt/creekside-cottage-online)。Astra 6.2 在初版基础上完善场景，内嵌 Three.js，做成了[离线版](https://github.com/Ma-Jt/creekside-cottage-offline)。 |
| Escape-V · ChuckJonas | 驾驶货运火箭从开普勒星出发，瞄准移动中的卫星，算好点火时机，给着陆留够燃料。 | Sol 6.2 Max · 作者自述 · [在线体验](https://escape-v.com/play/gpt-6-2-sol-codex-max/) · [源码](https://github.com/ChuckJonas/escape-v-eval/tree/main/games/gpt-6.2-sol--codex--max) · [生成记录](https://escape-v.com/games/gpt-6-2-sol-codex-max/) |

<a href="https://escape-v.com/play/gpt-6-2-sol-codex-max/"><img src="https://escape-v.com/img/gpt-6-2-sol-codex-max.flight.webp" alt="从开普勒星飞向伊奥纳的航线" width="360"></a>

<a href="https://github.com/zhzh2001/dragon"><img src="https://raw.githubusercontent.com/zhzh2001/dragon/main/docs/media/roster.jpg" alt="飞行模拟项目中的六种飞龙" width="640"></a>
<a href="https://viktorkav.com.br/apoio/uno-com-escada/astra/"><img src="https://viktorkav.com.br/apoio/assets/uno-com-escada/astra-largada.webp" alt="Serra do Lume，一辆车顶绑着梯子的蓝色 Fiat Uno 停在维修区旁" width="350"></a>

## 科学与工程

| 作品 | GPT-6.2 做了什么 | 来源 |
| --- | --- | --- |
| 山路底盘动力学 | Astra 建车模、编写轮胎与悬挂的 Python 求解器，再用 Blender 把结果做成动画。 | [官方视频和说明](https://openai.com/index/introducing-gpt-6-2-astra-sol/#computer-use-and-interactive-web-design) |
| 遥控越野车装配 | Astra 逐件建立装配模型，展示零部件如何装到一起。 | [官方展示](https://openai.com/index/introducing-gpt-6-2-astra-sol/#computer-use-and-interactive-web-design) |
| 直列六缸发动机 | Astra 按部件构建发动机模型。 | [官方展示](https://openai.com/index/introducing-gpt-6-2-astra-sol/#computer-use-and-interactive-web-design) |
| Marina City 纸灯 | Astra 把建筑参考照片变成 CAD 设计和纸灯制作网页，实体灯由人组装。 | [设计过程和工具入口](https://openai.com/index/introducing-gpt-6-2-astra-sol/#computer-use-and-interactive-web-design) |
| PELAGOS 风电控制台 · 阿江 | 展示天气回放、风机告警和维护工单的 3D 运维演示。 | Astra，作者报告的发布前作品。[制作记录](https://ajiang.me/en/toolbox/video-426-astra/#wind) · [在线体验](https://ajiang.me/demos/pelagos/gpt-6-2-astra/) · [各模型同题作品](https://ajiang.me/en/toolbox/pelagos/) |
| Verdant 花园模拟器 · Ramanpal Singh | 作者称使用 Sol 6.2 Ultra 编程，并用图像生成工具制作纹理与插画，计为混合流程。可种植、浇水和修剪，观察光照竞争、授粉及 SVG 生态图表。 | [11 月 19 日录屏、提示词与测试](https://promptslove.com/blog/gpt-6-2-sol-review/)。作者指出植物数量有上限，每次都从预设树木开始；测试浏览器中未能验证延时录像导出。 |
| 两帧视频重建布景 | Astra 从两帧视频在 Blender 中重建房间，调整陈设与灯光，再将它做成可交互空间和虚拟摄像头背景。 | [OpenAI 11 月 17 日官方演示](https://www.youtube.com/watch?v=tKoDPOrLMX0)。仅有录屏，未找到公开体验地址或源码。 |
| Eksen 地球模拟器 · Avenox | 旋转地球，探索季节、日照和延伸至 2100 年的三种排放情景。气候计算采用简化的教学模型。 | Sol 6.2 Medium，Ultra Fast · 作者报告的 11 月 18 日测试。[提示词、截图与说明](https://github.com/avenoxai/astra-notlari/tree/main/testler/04-sol-ultrafast) · [单文件 HTML 源码](https://github.com/avenoxai/astra-notlari/blob/main/testler/04-sol-ultrafast/sonuc/eksen-dunya-simulasyonu.html)。 |
| ChemViz Studio · @DeryaTR_ | 一款 macOS 化学应用，可以导入分子并旋转查看三维构象。录屏中展示了丁烷的一种构象。 | Astra 6.2 · 作者报告。演示旁白使用 Higgsfield 制作。[作者原帖与录屏](https://x.com/DeryaTR_/status/2123140175807304163) |
| 仓鼠闹钟（Astra） · KostiKoNeuro | 用半速观察这套八步机关，看一片吐司如何弹起、撞响铃铛，叫醒仓鼠 Pip。 | Astra 6.2 · 作者报告。[演示、提示词与测试记录](https://kostikoneuro.github.io/astra-6-2-solo/2-goldberg/?lang=en) · [源码](https://github.com/KostiKoNeuro/astra-6-2-solo/tree/main/2-goldberg) |
| 仓鼠闹钟（Sol） · KostiKoNeuro | 同一提示词下，Sol 设计了九步机关。作者指出，骨牌还没倒下，红球就先滚了起来，但最后仍能敲响铃铛。 | Sol 6.2 · 作者报告。[演示、提示词与测试记录](https://kostikoneuro.github.io/gpt-6-2-sol-solo/2-goldberg/?lang=en) · [源码](https://github.com/KostiKoNeuro/gpt-6-2-sol-solo/tree/main/2-goldberg) |
| 维京盾牌手机架（Astra） · DarthJML | 两只支脚把盾牌竖起来，中间留出穿充电线的空隙。 | Astra 6.2 · 作者报告 · [OpenSCAD 源码](https://github.com/DarthJML/viking-fjord-bench/blob/main/cad-bench/gpt-6.2-astra.scad) · [渲染图与 STL](https://darthjml.github.io/viking-fjord-bench/cad-bench/) |
| 维京盾牌手机架（Sol） · DarthJML | Sol 把盾牌平放当底座，用两块竖起的支板托住手机。 | Sol 6.2 · 作者报告 · [OpenSCAD 源码](https://github.com/DarthJML/viking-fjord-bench/blob/main/cad-bench/gpt-6.2-sol.scad) · [渲染图与 STL](https://darthjml.github.io/viking-fjord-bench/cad-bench/) |
| Fluxlab 托卡马克 · alesha-pro | Astra 6.2 xhigh · 在反应堆剖面上调节加热功率和燃料供给，观察模拟脉冲期间的磁力线和聚变增益。 | 作者自述 · [在线体验](https://bench-portal.pages.dev/games/tokamak-fusion-astra/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/tokamak-fusion-astra) |
| 纹影风洞 · alesha-pro | Astra 6.2 xhigh · 调节马赫数，转动纹影仪的刀口，观察楔形体周围的激波。 | 作者自述 · [在线体验](https://bench-portal.pages.dev/games/schlieren-tunnel-astra/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/schlieren-tunnel-astra) |
| Beamline 粒子探测器 · alesha-pro | Astra 6.2 xhigh · 逐帧查看模拟碰撞后的前 25 纳秒。在简化的探测器中调节磁场，观察粒子径迹怎样弯曲。 | 作者自述 · [在线体验](https://bench-portal.pages.dev/games/cern-collider-astra/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/cern-collider-astra) |
| 磁流体实验室 · alesha-pro | Astra 6.2 xhigh · 改变磁场和表面张力，观察液面何时冒出尖峰，再对照色散曲线。 | 作者自述 · [在线体验](https://bench-portal.pages.dev/games/ferrofluid-rosensweig-astra/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/ferrofluid-rosensweig-astra) |
| 磁通钉扎演示 · alesha-pro | Astra 6.2 xhigh · 用液氮冷却超导体，再用激光加热。切到剖面视图，查看沿轨道运动时被钉扎的磁通。 | 作者自述 · [在线体验](https://bench-portal.pages.dev/games/quantum-maglev-astra/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/quantum-maglev-astra) |
| Tensor Terrarium 液冷机箱 · alesha-pro | Astra 6.2 xhigh · 切换 GPU 负载，观察模拟机箱里的风扇转速、冷却液温度和循环流量如何变化。 | 作者自述 · [在线体验](https://bench-portal.pages.dev/games/liquid-cooled-gpu-terrarium-astra/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/liquid-cooled-gpu-terrarium-astra) |
| uBag 纸袋用料计算器 · Anton Magomedov | 输入纸袋尺寸，对照展开图与 3D 样袋，估算整批订单的胶带用量。展开图仅作示意。 | 混合流程 · Sol 6.2 与 DeepSeek V4.1 Flash · 作者自述 · [在线体验](https://sunpole.github.io/uBag/) · [源码与说明](https://github.com/sunpole/uBag) |
| 牛顿棱镜实验台 · alesha-pro | 转动棱镜、移动透镜，观察分光后各色光束落在实验台的什么位置。 | Astra 6.2 xhigh · 作者自述 · [在线体验](https://bench-portal.pages.dev/games/newton-prism-lab/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/newton-prism-lab) |
| 克尔黑洞 · alesha-pro | 分别打开和关闭多普勒效应，对比旋转黑洞吸积盘两侧的亮度和颜色。 | Astra 6.2 xhigh · 作者自述 · [在线体验](https://bench-portal.pages.dev/games/kerr-black-hole-astra/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/kerr-black-hole-astra) |
| 沙摆画线 · alesha-pro | 改变摆锤的初始能量，看黄铜摆锤在沙面上划出花瓣状曲线。抹平沙面就能重画。 | Astra 6.2 xhigh · 作者自述 · [在线体验](https://bench-portal.pages.dev/games/kinetic-sand-pendulum-cathedral/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/kinetic-sand-pendulum-cathedral) |
| Kinetic 机械臂 · dmoliveira | 启动装配程序，观察机械臂摆放三块积木时，肩、肘、腕三个关节的角度怎样变化。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=041/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/041/sol/01) |
| Stack Lab 振动台 · dmoliveira | 选定振动频率，逐步增大振幅，观察哪块积木最先失去支撑。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=375/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/375/sol/01) |
| 陀螺进动 · dmoliveira | 设定转速和倾角，沿球面追踪转轴末端的轨迹，比较每一秒内转轴扫过的角度。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=383/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/383/sol/01) |
| 弦上的驻波 · dmoliveira | 拖动右侧夹具缩短琴弦，切换前三阶共振模式，观察波节的位置。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=454/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/454/sol/01) |
| 洛伦兹吸引子 · dmoliveira | 微调其中一条轨迹的起点，从下方曲线观察两条轨迹之间的距离如何随时间变化。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=099/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/099/sol/01) |
| Flux Lab 磁场实验 · dmoliveira | 拖动两块条形磁铁，或翻转磁极，观察模拟铁屑如何重新排列。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=109/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/109/sol/01) |
| 刹车实验 · dmoliveira | 让两辆小车分别急刹和缓刹，逐帧比较车上哪件物体滑得最远。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=389/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/389/sol/01) |
| 八块模拟电路板的拼板设计 · Qinyun-Shiyu | Sol 6.2 把八块电路板拼成一版，生成制板文件。团队分板后逐块做了台架测试。 | 混合流程，早期 GPT 模型和 Gemini 也参与了设计 · 作者自述 · [设计分工](https://github.com/Qinyun-Shiyu/llm-assisted-analog-pcb-bench#ai-design-workflow) · [实测结果](https://github.com/Qinyun-Shiyu/llm-assisted-analog-pcb-bench#measured-results) |
| 时间膨胀 · dmoliveira | 把相对速度调到光速的八成。实验室的钟走过 20 秒，运动的钟只走过 12 秒，右侧时空图画出了两条世界线。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=098/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/098/sol/01) |
| 房间共振 · dmoliveira | 在驻波图上拖动声源和听音位置，把墙面材料从混凝土换成泡沫，比较模拟声级的变化。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=100/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/100/sol/01) |
| 体素拆解实验室 · alesha-pro | 切掉模型桥的一处支撑，看看哪些方块会一起落下。撤销这一步，再换个位置试试。 | Astra 6.2 xhigh · 作者自述 · [在线体验](https://bench-portal.pages.dev/games/teardown-voxel-demolition-astra/) · [源码与说明](https://github.com/alesha-pro/bench-portal/tree/main/games/teardown-voxel-demolition-astra) |
| 曲柄滑块机构 · dmoliveira | 分别调节连杆长度和曲柄半径，对照活塞行程与曲柄直径，再看一圈内的速度变化。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=395/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/395/sol/01) |
| 滑轮组 · dmoliveira | 用不同股数的承重绳把同一重物提升一米，看看理想滑轮组省了多少力，又要多拉多长的绳子。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=396/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/396/sol/01) |
| 链传动 · dmoliveira | 改变从动链轮的齿数，对照仿真转速和按齿数比算出的转速。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=397/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/397/sol/01) |
| 悬索桥实验室 · dmoliveira | 调整卡车过桥的速度，看看桥面的最大挠度与虚线所示的各位置静载挠度相差多少。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=398/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/398/sol/01) |
| 两组双摆 · dmoliveira | 让两组双摆的初始角度略有不同，沿着轨迹观察下方两个摆球何时分开、何时又靠近。 | Sol 6.2 xhigh · 作者自述 · [在线体验](https://dmoliveira.github.io/renderfolio/?detail=400/sol/01) · [源码与运行记录](https://github.com/dmoliveira/renderfolio/tree/main/public/runs/400/sol/01) |

<a href="https://dmoliveira.github.io/renderfolio/?detail=395/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/395/sol/01/preview.jpg" alt="曲柄、活塞和下方的位移与速度曲线" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=396/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/396/sol/01/preview.jpg" alt="滑轮组吊起 40 千克的重物" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=397/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/397/sol/01/preview.jpg" alt="链条绕过一大一小两个链轮" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=398/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/398/sol/01/preview.jpg" alt="悬索桥上的黄色卡车和下方的挠度曲线" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=400/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/9eac9c5b061de7a5cb9a3dd4da9a1682d5515163/public/runs/400/sol/01/preview.jpg" alt="两组双摆留下的青色与橙色轨迹" width="295"></a>

<a href="https://dmoliveira.github.io/renderfolio/?detail=098/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/4cbbdce5c3af53df9cdae4529465afd1b4d2bd66/public/runs/098/sol/01/preview.jpg" alt="分别显示 20 秒和 12 秒的时钟与时空图" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=100/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/4cbbdce5c3af53df9cdae4529465afd1b4d2bd66/public/runs/100/sol/01/preview.jpg" alt="房间声压图上的扬声器与麦克风标记" width="295"></a>
<a href="https://bench-portal.pages.dev/games/teardown-voxel-demolition-astra/"><img src="https://bench-portal.pages.dev/games/teardown-voxel-demolition-astra/cover.webp" alt="微缩灯塔散成一块块体素" width="295"></a>

<a href="https://dmoliveira.github.io/renderfolio/?detail=099/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/8338c73df634eb5cd609089109be9c72fe3b0f3c/public/runs/099/sol/01/preview.jpg" alt="两条洛伦兹轨迹和下方的间距曲线" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=109/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/8338c73df634eb5cd609089109be9c72fe3b0f3c/public/runs/109/sol/01/preview.jpg" alt="两块磁铁周围沿磁场排列的铁屑" width="295"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=389/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/8338c73df634eb5cd609089109be9c72fe3b0f3c/public/runs/389/sol/01/preview.jpg" alt="两辆载有相同物体的小车以不同减速度刹车" width="295"></a>
<a href="https://github.com/Qinyun-Shiyu/llm-assisted-analog-pcb-bench"><img src="https://raw.githubusercontent.com/Qinyun-Shiyu/llm-assisted-analog-pcb-bench/42be7ba8bc9cc7e3f3de011632b2e7db2f685261/hardware/combined-100x100/T1-T8-Gerber-TOP-BOTTOM.png" alt="八块电路板拼板的正反面渲染图" width="410"></a>

<a href="https://dmoliveira.github.io/renderfolio/?detail=383/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/e6a34dbc7b6a8291650af349e6a32690b40f4c8b/public/runs/383/sol/01/preview.jpg" alt="橙色陀螺周围的青色轨迹" width="320"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=454/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/e6a34dbc7b6a8291650af349e6a32690b40f4c8b/public/runs/454/sol/01/preview.jpg" alt="振动的弦和三幅振型图" width="320"></a>

<a href="https://bench-portal.pages.dev/games/newton-prism-lab/"><img src="https://bench-portal.pages.dev/games/newton-prism-lab/cover.webp" alt="棱镜将白光分成彩色光带" width="224"></a>
<a href="https://bench-portal.pages.dev/games/kerr-black-hole-astra/"><img src="https://bench-portal.pages.dev/games/kerr-black-hole-astra/cover.webp" alt="黑洞周围弯曲的光带" width="224"></a>
<a href="https://bench-portal.pages.dev/games/kinetic-sand-pendulum-cathedral/"><img src="https://bench-portal.pages.dev/games/kinetic-sand-pendulum-cathedral/cover.webp" alt="在沙面上划出曲线的黄铜摆锤" width="224"></a>

<a href="https://dmoliveira.github.io/renderfolio/?detail=041/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/60a03f2ea503ad87d631a9b28c14403e06e1153a/public/runs/041/sol/01/preview.jpg" alt="橙色机械臂和三块彩色积木" width="224"></a>
<a href="https://dmoliveira.github.io/renderfolio/?detail=375/sol/01"><img src="https://raw.githubusercontent.com/dmoliveira/renderfolio/60a03f2ea503ad87d631a9b28c14403e06e1153a/public/runs/375/sol/01/preview.jpg" alt="振动台上叠放的多边形积木" width="224"></a>

<a href="https://bench-portal.pages.dev/games/tokamak-fusion-astra/"><img src="https://bench-portal.pages.dev/games/tokamak-fusion-astra/cover.webp" alt="托卡马克剖面中发光的等离子体环" width="224"></a>
<a href="https://bench-portal.pages.dev/games/schlieren-tunnel-astra/"><img src="https://bench-portal.pages.dev/games/schlieren-tunnel-astra/cover.webp" alt="菱形楔周围的激波" width="224"></a>
<a href="https://bench-portal.pages.dev/games/cern-collider-astra/"><img src="https://bench-portal.pages.dev/games/cern-collider-astra/cover.webp" alt="圆筒形探测器内的粒子径迹" width="224"></a>

<a href="https://bench-portal.pages.dev/games/ferrofluid-rosensweig-astra/"><img src="https://bench-portal.pages.dev/games/ferrofluid-rosensweig-astra/cover.webp" alt="圆盘上竖起的黑色磁流体尖峰" width="224"></a>
<a href="https://bench-portal.pages.dev/games/quantum-maglev-astra/"><img src="https://bench-portal.pages.dev/games/quantum-maglev-astra/cover.webp" alt="悬浮在轨道上方的超导样品" width="224"></a>
<a href="https://bench-portal.pages.dev/games/liquid-cooled-gpu-terrarium-astra/"><img src="https://bench-portal.pages.dev/games/liquid-cooled-gpu-terrarium-astra/cover.webp" alt="露出铜管的 GPU 液冷机箱" width="224"></a>

<a href="https://github.com/DarthJML/viking-fjord-bench/blob/main/cad-bench/gpt-6.2-astra.scad"><img src="https://raw.githubusercontent.com/DarthJML/viking-fjord-bench/4a205549196e1691d2942238c2b0d71399c1e592/cad-bench/gpt-6.2-astra-front.png" alt="Astra 的立式盾牌手机架" width="270"></a>
<a href="https://github.com/DarthJML/viking-fjord-bench/blob/main/cad-bench/gpt-6.2-sol.scad"><img src="https://raw.githubusercontent.com/DarthJML/viking-fjord-bench/4a205549196e1691d2942238c2b0d71399c1e592/cad-bench/gpt-6.2-sol-front.png" alt="Sol 的平放式盾牌底座" width="270"></a>

DarthJML 检查了两份模型的网格。上图为渲染效果，作者发布对照时还没有实际打印。

<a href="https://kostikoneuro.github.io/astra-6-2-solo/2-goldberg/?lang=en"><img src="https://kostikoneuro.github.io/astra-6-2-solo/media/t2.jpg" alt="Astra 的八步机关，烤面包机和铃铛旁坐着仓鼠 Pip" width="330"></a>
<a href="https://kostikoneuro.github.io/gpt-6-2-sol-solo/2-goldberg/?lang=en"><img src="https://kostikoneuro.github.io/gpt-6-2-sol-solo/media/t2.jpg" alt="Sol 的九步机关，画面中有斜坡、骨牌和滑轮" width="330"></a>

<a href="https://github.com/avenoxai/astra-notlari/tree/main/testler/04-sol-ultrafast"><img src="https://raw.githubusercontent.com/avenoxai/astra-notlari/main/testler/04-sol-ultrafast/sonuc/dunya-simulasyonu-klip-son.jpg" alt="Eksen 地球、日照控制与教学气候情景" width="480"></a>

<a href="https://x.com/DeryaTR_/status/2123140175807304163"><img src="https://pbs.twimg.com/amplify_video_thumb/2123139873272221696/img/FsmL6BZ9w5NbRXxl.jpg" alt="ChemViz Studio 中的丁烷三维构象" width="480"></a>

<a href="https://www.youtube.com/watch?v=tKoDPOrLMX0"><img src="https://i.ytimg.com/vi/tKoDPOrLMX0/hqdefault.jpg" alt="OpenAI 视频缩略图：演示者两侧分别呈现房间线框与渲染后的室内场景" width="480"></a>

想看模型如何完成完整的科研任务，可以查 [Terminal-Bench-Science 0.1](https://www.terminal-bench-science.ai/announcement) 和[各模型的评测结果](https://artificialanalysis.ai/evaluations/terminal-bench-science)。

还可以在 Oneshot Visuals 里对照两款模型做的[手压泵剖面图、直线连杆机构和耦合摆](COMMUNITY.zh-CN.md#oneshot-visuals)。

## 早期 GPT 作品对照

| 作品 | 模型 | 入口 |
| --- | --- | --- |
| Void Explorer · 程序生成的太空探索 | GPT-6 Astra | [体验](https://void-explorer.openai.chatgpt.site/) · [制作笔记](https://developers.openai.com/showcase/void-explorer) |
| Tidegarden · 有潮汐与珊瑚礁的岛屿 | GPT-6 Astra | [体验](https://tidegarden.openai.chatgpt.site/) · [制作笔记](https://developers.openai.com/showcase/tidegarden) |
| Clockwork Observatory · 会变形的 WebGL 机械 | GPT-6 Astra | [体验](https://kinetic-architecture-astra-20260901.openai.chatgpt.site/) · [制作笔记](https://developers.openai.com/showcase/impossible-kinetic-architecture) |
| Sunwake · 驾帆船去找灯塔 | GPT-6 Astra | [体验](https://sunwake-the-last-light.openai.chatgpt.site/) · [制作笔记](https://developers.openai.com/showcase/sunwake) |
| Felt Dot · 用同一张参考图做两款 3D 角色 | GPT-6.1 Sol 对比 Claude Opus 5.5 | [源码、提示词和对照](https://github.com/okonio/felt-dot-gpt-vs-opus) |
| 挖掘机控制与游戏原型 | 作者在 Codex 里选的是 GPT-6.1 Sol Max | [原帖和录屏](https://www.reddit.com/r/threejs/comments/1xru46w/gpt62_sol_seems_to_have_made_a_huge_leap_in_3d/) |

想找适用于多个模型的程序化几何、材质、地形和动画素材，可以看 [Awesome Code-Native 3D](https://github.com/jiachengliu12345/awesome-code-native-3d)。

## 收录说明

- **体验**指可访问的在线作品。**公开源码**指能查看实现，是否可以复用要看各项目的许可证。录像和图片会标明。
- **官方**指发布方明确标注模型。社区作品按作者说法记录，推测路由的案例会单独注明。[OpenAI 正式发布于 2026 年 11 月 17 日](https://community.openai.com/t/gpt-6-2-astra-and-sol-are-now-available/1417531)。
- 数字按本页和社区作品集中的独立 GPT-6.2 卡片、表格条目统计；预览图和重复链接不另计，一行列出的作品集计一条。并列对照归入主要展示的 GPT-6.2 模型。同一作品由多个模型制作，或对照单模型和多模型两种制作流程，计入混合案例。每天复查，有内容变更才刷新更新日期。

## 投稿

欢迎用 Issue 或 PR 分享作品。请附上原帖或源码仓库、准确的模型版本，以及可用的试玩或录像链接。如果作者只是在猜测路由，也欢迎注明。能找到开源许可证或原始提示词的话，请一并附上。
