# Awesome GPT-6.2

<sub>English · <a href="README.zh-CN.md">简体中文</a> · Last Updated 2026-12-22</sub>

[**Terrarium on GitHub**](https://github.com/AI-Terrarium/terrarium) · [Browse the gallery](https://terraium.ai/) · [Source archive](https://huggingface.co/datasets/AI-Terrarium/terrarium-open-works)

Explore 3D work built with GPT-6.2, compare models on the same brief, and find code you can inspect. Terrarium collects work from more models, along with the code and prompts their creators share.

[**Play Forest Walks**](https://forest-walks-at-dusk.openai.chatgpt.site/) · [**Watch Sol demos**](#3d--sol-62) · [**Compare models**](https://artificialanalysis.ai/3d/explorer) · [**Find code**](#source-available)

<a href="https://github.com/AI-Terrarium/terrarium"><img src="https://raw.githubusercontent.com/AI-Terrarium/terrarium/main/assets/banner.webp" alt="Terrarium catalog of 3D games and interactive worlds" width="768"></a>

124 GPT-6.2 entries (59 Astra · 53 Sol · 12 mixed) · [All Astra 3D](#3d--astra-62) · [Creative coding](#creative-coding) · [Science and engineering](#science-and-engineering) · [Community gallery](COMMUNITY.md)

## Model performance

| Measure | Astra 6.2 | Sol 6.2 |
| --- | --- | --- |
| AA-3D Elo (Max) | **1,318 ± 31** | **1,259 ± 28** |
| API input / output | **$8 / $40** | **$2 / $10** |

[Artificial Analysis published these scores on November 17, 2026](https://artificialanalysis.ai/articles/openai-has-the-2-model-in-the-intelligence-index-with-the-release-of-gpt-6-2-astra-and-gpt-6-2-sol/). Judges chose between two anonymous builds of the same brief. The ranges show 95% confidence intervals. OpenAI’s launch prices are per million tokens. The live leaderboard and measured costs below cover AA-3D v2.

[Try the same tasks](https://artificialanalysis.ai/3d/explorer) · [Live leaderboard](https://artificialanalysis.ai/evaluations/aa-3d#aa-3d-leaderboard) · [Measured cost per task](https://artificialanalysis.ai/evaluations/aa-3d#cost) · [API pricing](https://openai.com/index/introducing-gpt-6-2-astra-sol/#pricing-and-availability)

## 3D · Astra 6.2

Explore Forest Walks or race through Meridian’s city circuit. The first eight projects link to official build notes. Further down, you can travel from the countryside into the city in a 3D version of the Qingming scroll.

<table>
<tr>
<td width="50%" valign="top"><a href="https://forest-walks-at-dusk.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/forest-walks/gallery-cover.webp" alt="Forest Walks · Thomas Ricouard" width="228"></a><br><b>Forest Walks</b><br><sub>Thomas Ricouard</sub><br>Explore the same forest in three visual styles and find a campfire by sound.<br><a href="https://forest-walks-at-dusk.openai.chatgpt.site/">Live</a> · <a href="https://developers.openai.com/showcase/forest-walks">Build notes</a></td>
<td width="50%" valign="top"><a href="https://escapement.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/escapement/gallery-cover.webp" alt="Escapement · Eric Provencher" width="228"></a><br><b>Escapement</b><br><sub>Eric Provencher</sub><br>Watch three marbles trigger a chain of mechanical mechanisms.<br><a href="https://escapement.openai.chatgpt.site/">Live</a> · <a href="https://developers.openai.com/showcase/escapement">Build notes</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://dot-rumble-arcade.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/dot-rumble/gallery-cover.webp" alt="Dot Rumble · Chaow Wu" width="228"></a><br><b>Dot Rumble</b><br><sub>Chaow Wu</sub><br>See how a reference silhouette becomes a rigged plush fighter and joins an arcade roster.<br><a href="https://dot-rumble-arcade.openai.chatgpt.site/">Live</a> · <a href="https://developers.openai.com/showcase/dot-rumble">Build notes</a></td>
<td width="50%" valign="top"><a href="https://light-and-matter.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/light-and-matter/gallery-cover.webp" alt="Light &amp; Matter · Eric Provencher" width="228"></a><br><b>Light &amp; Matter</b><br><sub>Eric Provencher</sub><br>Walk through a museum of materials, reflections, lighting, and effects.<br><a href="https://light-and-matter.openai.chatgpt.site/">Live</a> · <a href="https://developers.openai.com/showcase/light-and-matter">Build notes</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://paris-atlas-street-explorer.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/paris-atlas/gallery-cover.webp" alt="Paris Atlas · Thomas Ricouard" width="228"></a><br><b>Paris Atlas</b><br><sub>Thomas Ricouard</sub><br>Walk or drive around Paris. The browser streams streets and buildings using geographic data. Some landmarks use photographs.<br><a href="https://paris-atlas-street-explorer.openai.chatgpt.site/">Live</a> · <a href="https://developers.openai.com/showcase/paris-atlas">Build notes</a></td>
<td width="50%" valign="top"><a href="https://cathedral-walk.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/notre-damn/gallery-cover.webp" alt="Notre Damn · Thomas Ricouard" width="228"></a><br><b>Notre Damn</b><br><sub>Thomas Ricouard</sub><br>Explore Notre-Dame, its chapels, and changing daylight in a 3D scene.<br><a href="https://cathedral-walk.openai.chatgpt.site/">Live</a> · <a href="https://developers.openai.com/showcase/notre-damn">Build notes</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://terrarium-glasshouse-studio.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/terrarium-glasshouse-studio/gallery-cover.webp" alt="Terrarium Glasshouse Studio · Katia Gil Guzman" width="228"></a><br><b>Terrarium Glasshouse Studio</b><br><sub>Katia Gil Guzman</sub><br>Arrange plants, moss, and branches in a glass garden and adjust the lighting.<br><a href="https://terrarium-glasshouse-studio.openai.chatgpt.site/">Live</a> · <a href="https://developers.openai.com/showcase/terrarium-glasshouse-studio">Build notes</a></td>
<td width="50%" valign="top"><a href="https://imac-g3-in-motion.openai.chatgpt.site/"><img src="https://developers.openai.com/showcase/imac-g3-in-motion/gallery-cover.webp" alt="iMac G3 in Motion · Dominik Kundel" width="228"></a><br><b>iMac G3 in Motion</b><br><sub>Dominik Kundel</sub><br>Scroll through the computer&#x27;s assembly and switch among shell colors.<br><a href="https://imac-g3-in-motion.openai.chatgpt.site/">Live</a> · <a href="https://developers.openai.com/showcase/imac-g3-in-motion">Build notes</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://finiking.github.io/model-lab/play/ashen-reach/"><img src="https://raw.githubusercontent.com/finiking/model-lab/71e379ca9c4f9c733d1b0b846d41aaf4ff68bbb8/play/ashen-reach/cover.jpg" alt="Ashen Reach · Fini Yang" width="228"></a><br><b>苍岚之境 · Ashen Reach</b><br><sub>Fini Yang · Astra, creator-reported prelaunch</sub><br>A third-person action RPG slice with melee, skills, and quest panels. Prelaunch model routing is unverified.<br><a href="https://finiking.github.io/model-lab/play/ashen-reach/">Live</a> · <a href="https://github.com/finiking/model-lab/tree/main/demos/ashen-reach">Source and creator notes</a></td>
<td width="50%" valign="top"><a href="https://rutinelabo.com/gpt-6-2-astra/"><img src="https://rutinelabo.com/blog/wp-content/uploads/2026/11/gpt-6-2-astra-images6.webp" alt="NIGHT PORT pinball table · RutineLabo" width="228"></a><br><b>NIGHT PORT</b><br><sub>RutineLabo · Astra xhigh, creator-reported</sub><br>A spaceport pinball table from a November 18 same-brief test. The author reports a remaining flipper-speed issue; the models used different clients.<br><a href="https://rutinelabo.com/gpt-6-2-astra/">Recording, preview, and test notes</a></td>
</tr>
<tr>
<td width="50%" valign="top"><b>Meridian Sound Racing</b><br><sub>OpenAI · Astra 6.2, official</sub><br>A futuristic city circuit with vehicle selection, sprint and Grand Prix events, and keyboard driving controls.<br><a href="https://meridian-futuristic-race.openai.chatgpt.site/">Live</a> · <a href="https://openai.com/index/introducing-gpt-6-2-astra-sol/#computer-use-and-interactive-web-design">Official model credit and recording</a></td>
<td width="50%" valign="top"><a href="https://finiking.github.io/model-lab/play/perihelion-astra/"><img src="https://raw.githubusercontent.com/finiking/model-lab/71e379ca9c4f9c733d1b0b846d41aaf4ff68bbb8/play/perihelion-astra/cover.jpg" alt="Perihelion · Astra · Fini Yang" width="228"></a><br><b>近日点 · Perihelion</b><br><sub>Fini Yang · Astra, creator-reported prelaunch</sub><br>A cycling pelican loops upside down through an eclipse. Seek along the timeline or change cameras; model routing is unverified.<br><a href="https://finiking.github.io/model-lab/play/perihelion-astra/">Live</a> · <a href="https://github.com/finiking/model-lab/tree/main/demos/pelican-perihelion">Prompt, source, and model comparison</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://news.sulat.com/2026/11/18/openai-gpt-6-2-astra-sol/"><img src="https://news.sulat.com/wp-content/uploads/2026/11/gpt-6-2-astra-one-shot-last-light-streetball-game.gif" alt="Last Light · 3-on-3 voxel streetball · Sulat" width="228"></a><br><b>Last Light streetball</b><br><sub>JP Caparas / Sulat · Astra 6.2, creator-reported</sub><br>Voxel 3-on-3 streetball on a dusk court, first to eleven. The link opens the creator’s recording.<br><a href="https://news.sulat.com/2026/11/18/openai-gpt-6-2-astra-sol/">Creator recording and model notes</a></td>
<td width="50%" valign="top"><a href="https://tests.jazii.dev/tests/gpt-6-2-astra-vesper/"><img src="https://tests.jazii.dev/tests/gpt-6-2-astra-vesper/card-poster.jpg" alt="Vesper: a river winds through a miniature mountain landscape in a brass frame" width="228"></a><br><b>Vesper: The River Engine</b><br><sub>@notjazii · Astra 6.2, creator-reported</sub><br>Draw a route to shape a 3D river landscape, follow a survey flight, or save a cartographic print.<br><a href="https://tests.jazii.dev/tests/gpt-6-2-astra-vesper/">Live</a> · <a href="https://tests.jazii.dev/">Creator’s November 18 test and prompt</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gangtao.github.io/qingming-3d/gpt-6-2-astra/"><img src="https://raw.githubusercontent.com/gangtao/qingming-3d/cb072ce9ebbcfa6581d3a55fb269d69a535c49aa/gpt-6-2-astra/preview/bridge.jpg" alt="Boats and pedestrians at Rainbow Bridge in the 3D scroll" width="228"></a><br><b>Along the River During the Qingming Festival</b><br><sub>gangtao · Astra 6.2 · creator-reported</sub><br>Start at Rainbow Bridge. Click the miniature scroll to follow the river into town or head out to the countryside.<br><a href="https://gangtao.github.io/qingming-3d/gpt-6-2-astra/">Live</a> · <a href="https://github.com/gangtao/qingming-3d/tree/main/gpt-6-2-astra">Source</a> · <a href="https://github.com/gangtao/qingming-3d">Build notes</a></td>
<td width="50%" valign="top"><a href="https://blenderbench.realityreprojector.com/runs/toon-frame__gpt-6.2-astra-think-xhigh__r1__20261118-120638"><img src="https://blenderbench.realityreprojector.com/api/renders/toon-frame__gpt-6.2-astra-think-xhigh__r1__20261118-120638/hero.png?width=640" alt="A flying robot carries a parcel over city rooftops" width="228"></a><br><b>Rooftop delivery</b><br><sub>BlenderBench · Astra 6.2 xhigh · creator-reported</sub><br>Orbit the delivery robot to see how a Blender scene produces a flat cartoon frame at sunset.<br><a href="https://blenderbench.realityreprojector.com/runs/toon-frame__gpt-6.2-astra-think-xhigh__r1__20261118-120638">Render and run log</a> · <a href="https://www.reddit.com/r/OpenAI/comments/1xzoup6/my_personal_project_blender_bench_gpt_62_astra/">Creator post</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://somora.ai/experiments/cerebro-build/runs/gpt-6.2-astra-max/index.html"><img src="https://raw.githubusercontent.com/thenaxon/somora-cerebro-build/994f63df1dc426a803b539fef7704e4fa4be9bea/runs/gpt-6.2-astra-max/media/poster.webp" alt="Cerebro server at the end of the assembly sequence" width="300"></a><br><b>Cerebro server assembly</b><br><sub>Somora · Astra 6.2 Max · creator-reported</sub><br>Drag to orbit the chassis as four GPUs slot into place. The live version adds synthesized sound to the assembly and first boot.<br><a href="https://somora.ai/experiments/cerebro-build/runs/gpt-6.2-astra-max/index.html">Live</a> · <a href="https://github.com/thenaxon/somora-cerebro-build/tree/main/runs/gpt-6.2-astra-max">Source and prompt</a></td>
<td width="50%" valign="top"><a href="https://kostikoneuro.github.io/astra-6-2-solo/5-hamsters/?lang=en"><img src="https://kostikoneuro.github.io/astra-6-2-solo/media/t5.jpg" alt="Hamsters beside a sunflower and a green wheel" width="300"></a><br><b>Sunflower Hollow</b><br><sub>KostiKoNeuro · Astra 6.2 · creator-reported</sub><br>Click a hamster to follow it around the cage. Its profile lists its parents and generation.<br><a href="https://kostikoneuro.github.io/astra-6-2-solo/5-hamsters/?lang=en">Demo and notes</a> · <a href="https://github.com/KostiKoNeuro/astra-6-2-solo/tree/main/5-hamsters/game">Source</a></td>
</tr>
<tr>
<td colspan="2" valign="top"><b>Elemental Atlas</b><br><sub>TheOrcDev · Astra 6.2 Ultra · creator-reported</sub><br>Watch sparks rise from a coal bed and mist twist into a funnel. Compare the wave and the floating crag with Sol’s take on the same four elements.<br><a href="https://4elements.dev/?model=astra-6.2-ultra">Live</a> · <a href="https://github.com/TheOrcDev/4elements/tree/main/apps/astra-6.2-ultra">Source</a> · <a href="https://github.com/TheOrcDev/4elements">Comparison</a></td>
</tr>
</table>

## 3D · Sol 6.2

The recordings and Perihelion build predate launch. The post-launch projects start with the timber-framed house. All model labels come from the creators.

<table>
<tr>
<td width="50%" valign="top"><a href="https://x.com/Mr_Salio/status/2119437812604838342"><img src="https://pbs.twimg.com/amplify_video_thumb/2119437684120707072/img/hWdo-zoXb1i1TRWG.jpg" alt="Temple and planet · @Mr_Salio" width="228"></a><br><b>Temple and planet</b><br><sub>@Mr_Salio</sub><br>A temple, clouds, and a great planet overhead. Creator reports no external assets.<br><a href="https://x.com/Mr_Salio/status/2119437812604838342">Creator recording</a></td>
<td width="50%" valign="top"><a href="https://x.com/TokenGremlin/status/2119409785900552548"><img src="https://pbs.twimg.com/amplify_video_thumb/2119409755286384640/img/FUyYzAl2XbSN0HDB.jpg" alt="Village from day to night · @TokenGremlin" width="228"></a><br><b>Village from day to night</b><br><sub>@TokenGremlin</sub><br>A river and cherry blossoms as lighting changes in one Three.js HTML file.<br><a href="https://x.com/TokenGremlin/status/2119409785900552548">Creator recording</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://x.com/teddyaisi/status/2119503047646908664"><img src="https://pbs.twimg.com/amplify_video_thumb/2119501790601416704/img/i9BaBVQpTiUsxyhD.jpg" alt="City in one HTML file · @teddyaisi" width="228"></a><br><b>City in one HTML file</b><br><sub>@teddyaisi</sub><br>A Three.js city the author reports is interactive and runs offline.<br><a href="https://x.com/teddyaisi/status/2119503047646908664">Creator recording</a></td>
<td width="50%" valign="top"><a href="https://x.com/Khazix0918/status/2119507514459144677"><img src="https://pbs.twimg.com/amplify_video_thumb/2119507467990413312/img/dCMmCV5ohy_PaqTY.jpg" alt="The End of Time · @Khazix0918" width="228"></a><br><b>The End of Time</b><br><sub>@Khazix0918</sub><br>A Three.js environment with mouse interaction. The creator shares the brief.<br>Sol, routing reported<br><a href="https://x.com/Khazix0918/status/2119507514459144677">Creator recording</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://x.com/AnikaCodes/status/2119858362318033315"><img src="https://pbs.twimg.com/amplify_video_thumb/2119849730087833600/img/ieJLfQURTiMhfGWt.jpg" alt="Summer to winter · @AnikaCodes" width="228"></a><br><b>Summer to winter</b><br><sub>@AnikaCodes</sub><br>A miniature glass-cased world whose lake freezes and trees turn white.<br><a href="https://x.com/AnikaCodes/status/2119858362318033315">Creator recording</a></td>
<td width="50%" valign="top"><a href="https://x.com/marcthecreatorr/status/2119437126194335764"><img src="https://pbs.twimg.com/amplify_video_thumb/2119436763835854848/img/KsFMXlW6f3Tq1QSc.jpg" alt="Sailing ship · @marcthecreatorr" width="228"></a><br><b>Sailing ship</b><br><sub>@marcthecreatorr</sub><br>Ship interiors, reflected light, and a day/night cycle. The author reports a single Three.js HTML file with no external 3D assets.<br><a href="https://x.com/marcthecreatorr/status/2119437126194335764">Creator recording</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://x.com/mirochill/status/2119886504751194537"><img src="https://pbs.twimg.com/amplify_video_thumb/2119886262043639809/img/-KGR-EqmRFBBH_OC.jpg" alt="Kitchen scene · @mirochill" width="228"></a><br><b>Kitchen scene</b><br><sub>@mirochill</sub><br>The creator relaxed the layout constraints to see how the model would arrange a kitchen.<br><a href="https://x.com/mirochill/status/2119886504751194537">Creator recording</a></td>
<td width="50%" valign="top"><a href="https://x.com/Huoimo/status/2119721282170425584"><img src="https://pbs.twimg.com/amplify_video_thumb/2119719941834162176/img/Smse4dp4h5m_TgG3.jpg" alt="Mathematical lion · @Huoimo" width="228"></a><br><b>Mathematical lion</b><br><sub>@Huoimo</sub><br>Signed distance fields for the body and hair strands for the mane, per the author.<br><a href="https://x.com/Huoimo/status/2119721282170425584">Creator recording</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://x.com/dragono64v/status/2120545025893474415"><img src="https://pbs.twimg.com/amplify_video_thumb/2120544954028273664/img/MW3Rlkiste-jkTTx.jpg" alt="Mechanical butterfly · @dragono64v" width="228"></a><br><b>Mechanical butterfly</b><br><sub>@dragono64v</sub><br>Gears drive the butterfly’s hinged wings.<br><a href="https://x.com/dragono64v/status/2120545025893474415">Creator recording</a></td>
<td width="50%" valign="top"><a href="https://x.com/Cayden970207/status/2119464819229344113"><img src="https://pbs.twimg.com/amplify_video_thumb/2119464225299152896/img/ZysGDL457Z-2Myr9.jpg" alt="Tornado · @Cayden970207" width="228"></a><br><b>Tornado</b><br><sub>@Cayden970207</sub><br>An interactive Three.js tornado. The creator shares the brief and describes a single run.<br>Sol Max, routing reported<br><a href="https://x.com/Cayden970207/status/2119464819229344113">Creator recording</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://x.com/pankajkumar_dev/status/2119469657291997366"><img src="https://pbs.twimg.com/amplify_video_thumb/2119468024617160704/img/cCAWrs6LweOR2fYT.jpg" alt="Black-hole lensing · @pankajkumar_dev" width="228"></a><br><b>Black-hole lensing</b><br><sub>@pankajkumar_dev</sub><br>A glowing accretion disk and a visual treatment of gravitational lensing.<br><a href="https://x.com/pankajkumar_dev/status/2119469657291997366">Creator recording</a></td>
<td width="50%" valign="top"><a href="https://x.com/pankajkumar_dev/status/2119465155109196254"><img src="https://pbs.twimg.com/amplify_video_thumb/2119464782411780096/img/6Oce_2WAtZ9DVeIg.jpg" alt="Supernova · @pankajkumar_dev" width="228"></a><br><b>Supernova</b><br><sub>@pankajkumar_dev</sub><br>A collapsing star and expanding shock waves rendered from code.<br><a href="https://x.com/pankajkumar_dev/status/2119465155109196254">Creator recording</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://x.com/Thomas_jorgen/status/2119673965576655211"><img src="https://pbs.twimg.com/amplify_video_thumb/2119673512298487808/img/QIzbsMnZoa3KfSZh.jpg" alt="Space Pirate · @Thomas_jorgen" width="228"></a><br><b>Space Pirate</b><br><sub>@Thomas_jorgen</sub><br>A browser game prototype with a seamless universe, crews, trade, and resource management.<br>Sol via TesanaAI<br><a href="https://x.com/Thomas_jorgen/status/2119673965576655211">Creator recording</a></td>
<td width="50%" valign="top"><a href="https://finiking.github.io/model-lab/play/perihelion-sol/"><img src="https://raw.githubusercontent.com/finiking/model-lab/71e379ca9c4f9c733d1b0b846d41aaf4ff68bbb8/play/perihelion-sol/cover.jpg" alt="Perihelion · Sol · Fini Yang" width="228"></a><br><b>近日点 · Perihelion</b><br><sub>Fini Yang · Sol, creator-reported prelaunch</sub><br>A cycling pelican loops upside down through an eclipse. Seek along the timeline or change cameras; model routing is unverified.<br><a href="https://finiking.github.io/model-lab/play/perihelion-sol/">Live</a> · <a href="https://github.com/finiking/model-lab/tree/main/demos/pelican-perihelion">Prompt, source, and model comparison</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://blenderbench.realityreprojector.com/runs/concept-to-model__gpt-6.2-sol-think-xhigh__r1__20261118-052610"><img src="https://blenderbench.realityreprojector.com/api/renders/concept-to-model__gpt-6.2-sol-think-xhigh__r1__20261118-052610/hero.png?width=640" alt="A tiled roof over a timber and stone façade" width="228"></a><br><b>Timber-framed house</b><br><sub>BlenderBench · Sol 6.2 xhigh · creator-reported</sub><br>Turn the model to inspect the roof tiles, timber framing and stonework that Sol built from concept art.<br><a href="https://blenderbench.realityreprojector.com/runs/concept-to-model__gpt-6.2-sol-think-xhigh__r1__20261118-052610">Render and run log</a> · <a href="https://www.reddit.com/r/OpenAI/comments/1xzoup6/my_personal_project_blender_bench_gpt_62_astra/">Creator post</a></td>
<td width="50%" valign="top"><a href="https://github.com/Ma-Jt/fernbend-cottage"><img src="https://raw.githubusercontent.com/Ma-Jt/fernbend-cottage/632427630c57933f840bd78d4feb1a7ada64de21/%E8%95%A8%E6%B9%BE%E5%B0%8F%E7%AD%91-%E5%AE%9E%E6%B5%8B%E9%A2%84%E8%A7%88.jpg" alt="Steep gable and round attic window beside a stream" width="228"></a><br><b>Fernbend Cottage</b><br><sub>Ma-Jt · Sol 6.2 · creator-reported</sub><br>Switch to the tea pavilion view and light the oil lamp independently of the cottage lights. The HTML works offline.<br><a href="https://github.com/Ma-Jt/fernbend-cottage">HTML source and preview</a></td>
</tr>
<tr>
<td width="50%" valign="top"><b>SKYDECK 747-8</b><br><sub>su600 · Sol 6.2 · creator-reported</sub><br>Frame a shot of a code-built 747-8, retract the landing gear or extend the flaps. Export a photo or the posed aircraft.<br><a href="https://747.su600.cn/studio/">Live</a> · <a href="https://github.com/su600/747-studio">Source</a></td>
<td width="50%" valign="top"><b>A walk through Calahorra</b><br><sub>germago00 · Sol 6.2 · creator-reported</sub><br>Walk from city hall to Plaza del Raso. Open the street map to pick a building and compare the façades with local photographs.<br><a href="https://germago00.github.io/plaza-del-raso-calahorra/sol62/">Live</a> · <a href="https://germago00.github.io/plaza-del-raso-calahorra/sol62/fuentes.html">Photos and data</a> · <a href="https://github.com/germago00/plaza-del-raso-calahorra">Source</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/BIXXEZ/panelka-bench/tree/main/results/01_gpt_62_sol/renders"><img src="https://raw.githubusercontent.com/BIXXEZ/panelka-bench/fe77b73ecc84bcd44cfb5bc31c3a565635fa7342/results/01_gpt_62_sol/renders/01_hero_34_day.jpg" alt="Five-storey apartment block with enclosed balconies and trees" width="300"></a><br><b>Panelka courtyard</b><br><sub>BIXXEZ · Sol 6.2 · creator-reported</sub><br>Six Blender renders take you from a view across the courtyard to the individual balconies and entrance benches.<br><a href="https://github.com/BIXXEZ/panelka-bench/tree/main/results/01_gpt_62_sol/renders">Six views</a> · <a href="https://github.com/BIXXEZ/panelka-bench">Comparison</a></td>
<td width="50%" valign="top"><a href="https://kostikoneuro.github.io/gpt-6-2-sol-solo/5-hamsters/?lang=en"><img src="https://kostikoneuro.github.io/gpt-6-2-sol-solo/media/t5.jpg" alt="A hamster climbing beside a slide and a green wheel" width="300"></a><br><b>Burrowdays</b><br><sub>KostiKoNeuro · Sol 6.2 · creator-reported</sub><br>Follow a hamster down the slide, then speed up time to watch new generations appear in the colony journal.<br><a href="https://kostikoneuro.github.io/gpt-6-2-sol-solo/5-hamsters/?lang=en">Demo and notes</a> · <a href="https://github.com/KostiKoNeuro/gpt-6-2-sol-solo/tree/main/5-hamsters/game">Source</a></td>
</tr>
<tr>
<td colspan="2" valign="top"><b>Elementa</b><br><sub>TheOrcDev · Sol 6.2 Ultra · creator-reported</sub><br>Select a sculpture to zoom in on the crest of a wave or orbit a tornado. Sol used the same brief as Astra’s Elemental Atlas.<br><a href="https://4elements.dev/?model=sol-6.2-ultra">Live</a> · <a href="https://github.com/TheOrcDev/4elements/tree/main/apps/sol-6.2-ultra">Source</a> · <a href="https://github.com/TheOrcDev/4elements">Comparison</a></td>
</tr>
</table>

Two more playable works have prelaunch claims, one attributed to Astra and one combining Sol and Fable. [The Snow Post and Childhood Rug Racer](COMMUNITY.md#playable)

## Creative coding

<a href="https://learn.chatgpt.com/guides/svg-3d-design#creating-vector-illustrations-for-the-web"><img src="https://learn.chatgpt.com/images/codex/svg-3d-design/tide-pool.webp" alt="Two GPT-6.2 Astra SVG tide-pool woodcuts" width="330"></a>
<a href="https://x.com/SahilPanhotra/status/2119461852426219747"><img src="https://pbs.twimg.com/tweet_video_thumb/HWnXS5UasAA-ZuN.jpg" alt="GPT-6.2 Sol moonlit pixel-art town" width="234"></a>

[Tide Pool Woodcut · Astra 6.2](https://learn.chatgpt.com/guides/svg-3d-design#creating-vector-illustrations-for-the-web) · [Moonlit Pixel-Art Town · Sol 6.2, creator-reported](https://x.com/SahilPanhotra/status/2119461852426219747)

| Work | Model | What to open |
| --- | --- | --- |
| Tide Pool Woodcut | Astra · official | Compare two editable SVGs. One was generated with reference art and a design skill. [Direct generation](https://cdn.openai.com/devhub/docs/codex/svg-3d-design/tide-pool-without-skill.svg) · [Reference-led version](https://cdn.openai.com/devhub/docs/codex/svg-3d-design/tide-pool-with-skill.svg) · [Build notes](https://learn.chatgpt.com/guides/svg-3d-design#creating-vector-illustrations-for-the-web) |
| Storm to Sunrise | Astra · official | A 2D SVG seascape where wind changes the waves and daylight shifts the palette. [Recorded animation and build notes](https://learn.chatgpt.com/guides/svg-3d-design#animating-svg-curves-and-colors-with-code) |
| Moth Field Guide Icon | Astra · official | One SVG shape in light and dark palettes, shown at app-store and home-screen sizes. [Design walkthrough](https://learn.chatgpt.com/guides/svg-3d-design#designing-app-icons-for-light-and-dark-mode) |
| Vanitas, Rendered · Ajiang | Astra · creator-reported prelaunch | A procedural still life rendered with a custom path tracer. [Prompt and revision images](https://ajiang.me/en/toolbox/video-426-astra/#vanitas) |
| Conchae Pelagicae · Ajiang | Astra · creator-reported prelaunch | Invented shells modeled in 3D and converted into copperplate-style linework. [Prompt and revision images](https://ajiang.me/en/toolbox/video-426-astra/#planche) |
| The Night Train · Ajiang | Astra · creator-reported prelaunch | A code-rendered paper lightbox with layered silhouettes and soft shadows. [Prompt and revision images](https://ajiang.me/en/toolbox/video-426-astra/#train) |
| City, day and night · AI/ML API | Astra · creator-reported | An animated 2D city with traffic and a day/night switch. The article includes a preview and HTML download; the Fable comparison used a different client. [Creator's comparison](https://aimlapi.com/blog/gpt-6-2-astra-vs-claude-fable-5-2) |
| The Mossbound Giant · Deathdadev | Astra Max · creator-reported | A 42-second anime short drawn in code, with chapter seeking and synthesized sound. The creator shares an Arena trace and notes later font and video repairs. [Live](https://Deathdadev.github.io/mossbound-giant/) · [Source and provenance](https://github.com/Deathdadev/mossbound-giant). No project reuse license was found. |
| Signal Almanac: Second Light · @notjazii | Astra 6.2 · creator-reported | A 50-second Canvas pixel film with a synthesized score, scene selection, and timeline seeking. [Live HTML](https://tests.jazii.dev/tests/gpt-6-2-astra-second-light/) · [Creator’s November 19 test](https://tests.jazii.dev/). |
| Stillpoint · @notjazii | Sol 6.2 · creator-reported | Hold still to unfold the scene, then draw and release a line of light. [Interactive short](https://tests.jazii.dev/tests/gpt-6-2-sol-stillpoint/) · [Creator’s November 18 test and prompt](https://tests.jazii.dev/). |
| Motion Studies · Qi Chen | Sol 6.2 in GitHub Copilot · creator-reported | Four coded animations with playback controls. Scrub through a paper valley that folds and unfolds, or watch lantern reflections move across a rainy Canvas 2D street. [Interactive gallery and production credits](https://turbo998.github.io/generative-visual-lab/demos/gpt-62-motion/index.en.html) |
| Plotter No. 2 · Shuryne | Astra 6.2 Max · creator-reported | Watch a blue pen shade a mountain range. The plotter tracks stroke count and pen travel for each layer. [Live](https://html-toys.shuryne.com/works/plotter-2/gpt-6.2-astra-max.html) · [HTML source](https://github.com/Shuryne/html-toys/blob/main/public/works/plotter-2/gpt-6.2-astra-max.html) · [Model credit](https://github.com/Shuryne/html-toys/blob/7ca785c65cb946c46576cef7d71d24ae9a058a56/public/assets/toys.js#L250-L256) |
| Spirograph Studio · Shuryne | Astra 6.2 Max · creator-reported | Change the gear tooth counts and pen position, then layer a second ink over the first rosette. [Live](https://html-toys.shuryne.com/works/spirograph-studio/gpt-6.2-astra-max.html) · [HTML source](https://github.com/Shuryne/html-toys/blob/main/public/works/spirograph-studio/gpt-6.2-astra-max.html) · [Model credit](https://github.com/Shuryne/html-toys/blob/7ca785c65cb946c46576cef7d71d24ae9a058a56/public/assets/toys.js#L388-L394) |
| Adventurer walk cycle (Astra) · geirsagberg | Astra 6.2 · creator-reported | Astra reuses the same body, limbs and backpack to build eight 32×32 frames. [Pixel data and code](https://github.com/geirsagberg/pixel-sprite-model-comparison/tree/main/astra) · [Shared brief](https://github.com/geirsagberg/pixel-sprite-model-comparison) |
| Adventurer walk cycle (Sol) · geirsagberg | Sol 6.2 · creator-reported | Sol draws each of six 32×32 frames as a full pixel grid using the same brief. [Pixel data and code](https://github.com/geirsagberg/pixel-sprite-model-comparison/tree/main/sol) · [Shared brief](https://github.com/geirsagberg/pixel-sprite-model-comparison) |
| ASCII Extruder · saeedghsh | Sol 6.2 · creator-reported | Give an SVG or PNG some depth, spin it in ASCII and scrub to any angle before saving a GIF. [Live](https://saeed.im/ascii_animator/) · [Source](https://github.com/saeedghsh/ascii_animator) |
| Visitors from the Future (阿阁 · 画外来物) · GENTEI30 | Sol 6.2 High · creator-reported | Pan across a blue-green landscape scroll to find ten objects from the future. Inspect a drone to follow it into the air. The scenery is drawn in Canvas. [Live](https://gentei30.github.io/ageyiwen-hd2d/) · [Prompt and source](https://github.com/GENTEI30/ageyiwen-hd2d) |
| Anatomy of a Model · Typelin | Sol 6.2 · creator-reported | Switch between five reasoning settings in this Chinese-language self-portrait to compare scores and time per task. [Live](https://arena.typelin.me/works/gpt-6-2-sol/) · [Source](https://github.com/Typelin/typlin-arena/tree/main/works-src/gpt-6-2-sol) |

<a href="https://gentei30.github.io/ageyiwen-hd2d/"><img src="https://raw.githubusercontent.com/GENTEI30/ageyiwen-hd2d/bde967473cfe0f3277472a71028ca6732f856dae/%E4%B8%BB%E8%A7%92%E5%9B%9B%E6%96%B9%E8%A1%8C%E8%B5%B0%E5%9B%BE.png" alt="Four-direction walking sprite sheet from the scroll game repository" width="145"></a>
<a href="https://arena.typelin.me/works/gpt-6-2-sol/"><img src="https://raw.githubusercontent.com/Typelin/typlin-arena/05518b2295329ab9086144609ca959abc79f3a21/public/shots/mini/gpt-6-2-sol.webp" alt="The red aperture on the cover of Sol’s interactive self-portrait" width="320"></a>

<a href="https://github.com/geirsagberg/pixel-sprite-model-comparison/tree/main/astra"><img src="https://raw.githubusercontent.com/geirsagberg/pixel-sprite-model-comparison/d37fb23bee75c056168b85aa7f134b242be01003/astra/walk.gif" alt="Astra’s green-hatted adventurer in eight frames" width="128"></a>
<a href="https://github.com/geirsagberg/pixel-sprite-model-comparison/tree/main/sol"><img src="https://raw.githubusercontent.com/geirsagberg/pixel-sprite-model-comparison/d37fb23bee75c056168b85aa7f134b242be01003/sol/walk.gif" alt="Sol’s six-frame walk cycle with a yellow hat" width="128"></a>

Both models wrote the pixel data directly. Astra’s adventurer wears green and Sol’s wears yellow.

Ajiang dates the three renders November 11–12, before launch, and reports that no image model was used. These are the creator's output images:

<a href="https://ajiang.me/en/toolbox/video-426-astra/#vanitas"><img src="https://ajiang.me/_astro/vanitas.BeYicIc0.webp" alt="Vanitas, Rendered: glass, lemon, oyster and pocket watch" width="160"></a>
<a href="https://ajiang.me/en/toolbox/video-426-astra/#planche"><img src="https://ajiang.me/_astro/planche-xiv.6IrQU_mf.webp" alt="Conchae Pelagicae: three invented shells in copperplate style" width="160"></a>
<a href="https://ajiang.me/en/toolbox/video-426-astra/#train"><img src="https://ajiang.me/_astro/night-train.BIf-HctJ.webp" alt="The Night Train: a rendered layered paper lightbox" width="240"></a>
<a href="https://aimlapi.com/blog/gpt-6-2-astra-vs-claude-fable-5-2"><img src="https://cdn.prod.website-files.com/65b8f36fa600366bc7cf9a67/6afcd933ccd11fb0245e2a85_gpt62-astra-city-test-1200.webp" alt="Astra's animated 2D city with illuminated windows and traffic" width="240"></a>

<a href="https://Deathdadev.github.io/mossbound-giant/"><img src="https://raw.githubusercontent.com/Deathdadev/mossbound-giant/main/verification/lighting.jpg" alt="Code-drawn forest and moss-covered giant" width="330"></a>

<a href="https://tests.jazii.dev/tests/gpt-6-2-astra-second-light/"><img src="https://tests.jazii.dev/tests/gpt-6-2-astra-second-light/card-poster.jpg" alt="Signal Almanac: a pixel-art lighthouse and boat above a playback timeline" width="330"></a>
<a href="https://tests.jazii.dev/tests/gpt-6-2-sol-stillpoint/"><img src="https://tests.jazii.dev/tests/gpt-6-2-sol-stillpoint/card-poster.jpg" alt="Stillpoint: curved gold and teal ribbons around a glowing center" width="330"></a>
<a href="https://turbo998.github.io/generative-visual-lab/demos/gpt-62-motion/index.en.html"><img src="https://turbo998.github.io/generative-visual-lab/demos/gpt-62-motion/media/pixel-city.webp" alt="Lantern Rain from Motion Studies, with amber lights reflected on a violet street" width="330"></a>

<a href="https://html-toys.shuryne.com/works/plotter-2/gpt-6.2-astra-max.html"><img src="https://raw.githubusercontent.com/Shuryne/html-toys/7ca785c65cb946c46576cef7d71d24ae9a058a56/public/covers/plotter-2/gpt-6.2-astra-max-576.webp" alt="Blue mountain ridges on the plotter bed beside a list of drawing layers" width="330"></a>
<a href="https://html-toys.shuryne.com/works/spirograph-studio/gpt-6.2-astra-max.html"><img src="https://raw.githubusercontent.com/Shuryne/html-toys/7ca785c65cb946c46576cef7d71d24ae9a058a56/public/covers/spirograph-studio/gpt-6.2-astra-max-576.webp" alt="Overlapping rosettes on the Orbis drawing plate with gear and ink controls" width="330"></a>

For a juggling lion on a bicycle and portraits drawn in code, see the [community art gallery](COMMUNITY.md#illustration-animation-and-design).

Compare [two cycling-pelican SVG animations](COMMUNITY.md#after-launch), made from the same brief with Astra and Sol in Codex. Both have public HTML source and hosted versions.

In the [community gallery](COMMUNITY.md#after-launch), watch two looping SVGs by KostiKoNeuro. Astra’s hamster bench-presses a sunflower seed, and Sol’s octopus plays the piano.

## Source available

| Work | What to explore | Access and provenance |
| --- | --- | --- |
| The Kite That Pulled the Sky | Interactive Canvas short film with animated storm clouds and a synthesized Web Audio score. | [Public source](https://github.com/PankajKumardev/The-Kite-That-Pulled-the-Sky) · [Creator post](https://x.com/pankajkumar_dev/status/2117948791496032542). Astra, creator-reported prelaunch. Source can be served locally. A reuse license was not located in the repository. |
| Ruby Kart | A fan-made browser kart racer with multiple courses, modes, and an offline HTML build. | [Repository](https://github.com/vvvvvvvvvashhh/ruby-kart) · [Live](https://ruby-kart-eight-circuits.vvvvvvvvvashhh.chatgpt.site/). Astra, creator-reported prelaunch test route. The repository documents MIT for original code and exclusions for embedded third-party material. The creator says the hosted build requires a GPT account. |
| Jelly Lab · Yari | A rainbow jelly toy with controls for poking, stretching, cutting, pinning, and heating. | Sol xhigh, creator-reported. [Public source](https://github.com/Yari-tuber/gpt62-vs-opus55-tests/tree/main/02_彩虹果冻/gpt-6.2-sol) · [Shared prompt, other model builds, and method](https://github.com/Yari-tuber/gpt62-vs-opus55-tests). MIT. The author used subscriptions and estimated API-equivalent costs; those figures are not paid API receipts. |
| Dragon flight sim · zhzh2001 | A playable C++20 flight and combat game. Its AI-assisted workflow spans Claude, Codex, and Hunyuan 3D; dated project notes specifically credit GPT-6.2 Astra in Codex with creature rigging and repairs. | Mixed workflow, creator-documented. [Project and rendered clips](https://github.com/zhzh2001/dragon) · [Astra model-generation notes](https://github.com/zhzh2001/dragon/blob/main/docs/MODEL_GENERATION.md). The project says the dragon models were generated with Hunyuan 3D; Astra is credited for selected rigging and repair jobs, not the whole game. |
| Serra do Lume · ViktorKav | Race a Fiat Uno with a ladder on its roof. A single HTML file generates the car and landscape in WebGPU. | Astra 6.2 Ultra, creator-reported. The November 17 run used the same brief as the Fable and Opus versions. The creator records 19 visual review rounds, later browser compatibility fixes and an API list-price estimate of $371.02 for the run. PolyForm Noncommercial 1.0.0. [Live build](https://viktorkav.com.br/apoio/uno-com-escada/astra/) · [Source and shared prompt](https://github.com/viktorkav/uno-com-escada) · [Run notes](https://github.com/viktorkav/uno-com-escada/blob/main/astra/PROCESSO.md) |
| Creekside Cottage · Ma-Jt | Explore a woodland cottage, a log bridge and a tea pavilion in a single HTML file. | Mixed workflow, creator-reported. The author restored the [original Sol 6.2 version](https://github.com/Ma-Jt/creekside-cottage-online) from saved code and edits. Astra 6.2 refined the scene and bundled Three.js for the [offline edition](https://github.com/Ma-Jt/creekside-cottage-offline). |

<a href="https://github.com/zhzh2001/dragon"><img src="https://raw.githubusercontent.com/zhzh2001/dragon/main/docs/media/roster.jpg" alt="Six dragon species shown in the project's flight simulator" width="640"></a>
<a href="https://viktorkav.com.br/apoio/uno-com-escada/astra/"><img src="https://viktorkav.com.br/apoio/assets/uno-com-escada/astra-largada.webp" alt="Serra do Lume, with a blue Fiat Uno carrying a ladder beside the pits" width="350"></a>

## Science and engineering

| Work | What GPT-6.2 did | Evidence |
| --- | --- | --- |
| Mountain-road chassis dynamics | Astra created a 3D car model, wrote a Python solver for tires and suspension, and animated the simulation in Blender. | [Official video and write-up](https://openai.com/index/introducing-gpt-6-2-astra-sol/#computer-use-and-interactive-web-design) |
| RC buggy assembly | Astra modeled the assembly part by part. | [Official showcase](https://openai.com/index/introducing-gpt-6-2-astra-sol/#computer-use-and-interactive-web-design) |
| Inline-six engine | A part-by-part model of a six-cylinder engine. | [Official showcase](https://openai.com/index/introducing-gpt-6-2-astra-sol/#computer-use-and-interactive-web-design) |
| Marina City paper lamp | Astra helped turn architectural reference photos into a CAD design and a lamp-builder site. A person assembled the physical lamp. | [Official design video and builder entry](https://openai.com/index/introducing-gpt-6-2-astra-sol/#computer-use-and-interactive-web-design) |
| PELAGOS wind-farm console · Ajiang | A 3D operations demo with weather replay, turbine alerts, and maintenance work orders. | Astra, creator-reported prelaunch. [Build notes](https://ajiang.me/en/toolbox/video-426-astra/#wind) · [Live](https://ajiang.me/demos/pelagos/gpt-6-2-astra/) · [Same-prompt model builds](https://ajiang.me/en/toolbox/pelagos/) |
| Verdant garden simulator · Ramanpal Singh | Sol 6.2 on Ultra with image-generated textures and illustrations, creator-reported mixed workflow. Plant, water, and prune a garden with light competition, pollination, and SVG ecology charts. | [November 19 recording, prompt, and tests](https://promptslove.com/blog/gpt-6-2-sol-review/). The author reports a plant cap and a preplanted starting layout; time-lapse export was not verified in their test browser. |
| Video set from two frames | Astra reconstructed a room in Blender from two video frames, then changed its decor and lighting and turned it into an interactive space and a virtual webcam background. | [OpenAI’s November 17 demonstration](https://www.youtube.com/watch?v=tKoDPOrLMX0). Recording only; no public build or source was found. |
| Eksen Earth simulator · Avenox | Rotate a globe and explore seasons, sunlight, and three emissions scenarios through 2100. The climate calculations are a simplified educational model. | Sol 6.2 Medium, Ultra Fast · creator-reported November 18 test. [Prompt, screenshot, and notes](https://github.com/avenoxai/astra-notlari/tree/main/testler/04-sol-ultrafast) · [Single-file HTML source](https://github.com/avenoxai/astra-notlari/blob/main/testler/04-sol-ultrafast/sonuc/eksen-dunya-simulasyonu.html). |
| ChemViz Studio · @DeryaTR_ | A macOS chemistry app that imports molecules and lets users rotate their 3D conformers. The recording shows a butane conformer. | Astra 6.2 · creator-reported. The creator used Higgsfield for the video narration. [Creator's post and recording](https://x.com/DeryaTR_/status/2123140175807304163) |
| The Wake-Up Machine (Astra) · KostiKoNeuro | Follow eight stages at half speed to see how a slice of toast rings the bell that wakes Pip the hamster. | Astra 6.2 · creator-reported. [Demo, prompt and tests](https://kostikoneuro.github.io/astra-6-2-solo/2-goldberg/?lang=en) · [Source](https://github.com/KostiKoNeuro/astra-6-2-solo/tree/main/2-goldberg) |
| The Wake-Up Machine (Sol) · KostiKoNeuro | The same brief produced a nine-stage machine. The creator reports that the red ball starts rolling before the dominoes fall, though the bell still rings. | Sol 6.2 · creator-reported. [Demo, prompt and tests](https://kostikoneuro.github.io/gpt-6-2-sol-solo/2-goldberg/?lang=en) · [Source](https://github.com/KostiKoNeuro/gpt-6-2-sol-solo/tree/main/2-goldberg) |
| Viking shield phone stand (Astra) · DarthJML | Two feet hold the shield upright. The gap between them leaves room for a charging cable. | Astra 6.2 · creator-reported · [OpenSCAD](https://github.com/DarthJML/viking-fjord-bench/blob/main/cad-bench/gpt-6.2-astra.scad) · [Renders and STL](https://darthjml.github.io/viking-fjord-bench/cad-bench/) |
| Viking shield phone stand (Sol) · DarthJML | Sol lays the shield flat and uses two raised fins to support the phone. | Sol 6.2 · creator-reported · [OpenSCAD](https://github.com/DarthJML/viking-fjord-bench/blob/main/cad-bench/gpt-6.2-sol.scad) · [Renders and STL](https://darthjml.github.io/viking-fjord-bench/cad-bench/) |

<a href="https://github.com/DarthJML/viking-fjord-bench/blob/main/cad-bench/gpt-6.2-astra.scad"><img src="https://raw.githubusercontent.com/DarthJML/viking-fjord-bench/4a205549196e1691d2942238c2b0d71399c1e592/cad-bench/gpt-6.2-astra-front.png" alt="Astra’s upright shield stand" width="270"></a>
<a href="https://github.com/DarthJML/viking-fjord-bench/blob/main/cad-bench/gpt-6.2-sol.scad"><img src="https://raw.githubusercontent.com/DarthJML/viking-fjord-bench/4a205549196e1691d2942238c2b0d71399c1e592/cad-bench/gpt-6.2-sol-front.png" alt="Sol’s phone stand with a flat shield base" width="270"></a>

DarthJML checked both digital meshes. The comparison shows renders of the stands before any physical print tests.

<a href="https://kostikoneuro.github.io/astra-6-2-solo/2-goldberg/?lang=en"><img src="https://kostikoneuro.github.io/astra-6-2-solo/media/t2.jpg" alt="Astra’s eight-stage machine with a toaster and a bell beside Pip" width="330"></a>
<a href="https://kostikoneuro.github.io/gpt-6-2-sol-solo/2-goldberg/?lang=en"><img src="https://kostikoneuro.github.io/gpt-6-2-sol-solo/media/t2.jpg" alt="Sol’s nine-stage machine with ramps, dominoes and a pulley" width="330"></a>

<a href="https://github.com/avenoxai/astra-notlari/tree/main/testler/04-sol-ultrafast"><img src="https://raw.githubusercontent.com/avenoxai/astra-notlari/main/testler/04-sol-ultrafast/sonuc/dunya-simulasyonu-klip-son.jpg" alt="Eksen globe, sunlight controls, and educational climate scenarios" width="480"></a>

<a href="https://x.com/DeryaTR_/status/2123140175807304163"><img src="https://pbs.twimg.com/amplify_video_thumb/2123139873272221696/img/FsmL6BZ9w5NbRXxl.jpg" alt="ChemViz Studio showing a 3D butane conformer" width="480"></a>

<a href="https://www.youtube.com/watch?v=tKoDPOrLMX0"><img src="https://i.ytimg.com/vi/tKoDPOrLMX0/hqdefault.jpg" alt="OpenAI video thumbnail showing a presenter between a wireframe room and its rendered interior" width="480"></a>

For scientific coding evaluation, see [Terminal-Bench-Science 0.1](https://www.terminal-bench-science.ai/announcement) and the [model-specific runs](https://artificialanalysis.ai/evaluations/terminal-bench-science).

## Related GPT work

| Work | Model | Links |
| --- | --- | --- |
| Void Explorer · procedural space exploration | GPT-6 Astra | [Live](https://void-explorer.openai.chatgpt.site/) · [Build notes](https://developers.openai.com/showcase/void-explorer) |
| Tidegarden · animated island and reef | GPT-6 Astra | [Live](https://tidegarden.openai.chatgpt.site/) · [Build notes](https://developers.openai.com/showcase/tidegarden) |
| Clockwork Observatory · transforming WebGL machinery | GPT-6 Astra | [Live](https://kinetic-architecture-astra-20260901.openai.chatgpt.site/) · [Build notes](https://developers.openai.com/showcase/impossible-kinetic-architecture) |
| Sunwake · sailing and lighthouse exploration | GPT-6 Astra | [Live](https://sunwake-the-last-light.openai.chatgpt.site/) · [Build notes](https://developers.openai.com/showcase/sunwake) |
| Felt Dot · same reference image used across two live characters | GPT-6.1 Sol vs. Claude Opus 5.5 | [Public source, prompt, and comparison](https://github.com/okonio/felt-dot-gpt-vs-opus) |
| Excavator controller and prototype | GPT-6.1 Sol Max selected by its creator | [Original discussion and recording](https://www.reddit.com/r/threejs/comments/1xru46w/gpt62_sol_seems_to_have_made_a_huge_leap_in_3d/) |

For a model-neutral catalog of procedural geometry, materials, terrain, and animation, see [Awesome Code-Native 3D](https://github.com/jiachengliu12345/awesome-code-native-3d).

## How entries are checked

- **Live** opens the hosted work. **Public source** points to code you can inspect. A recording is labeled as such. Reuse permissions are stated where a license can be found.
- **Official** attribution comes from the publisher. **Creator-reported** attribution comes from the maker. **Routing uncertain** marks an inferred model checkpoint. Prelaunch dates are relative to [OpenAI's November 17, 2026 announcement](https://community.openai.com/t/gpt-6-2-astra-and-sol-are-now-available/1417531).
- The counts cover unique GPT-6.2 entries shown as gallery cards or table rows here and in the community gallery. Preview images and repeated links do not add entries; a collection listed in one row counts once. A side-by-side comparison is attributed to the featured GPT-6.2 model. A mixed workflow uses multiple models to produce a result or compares that approach with a single-model run. We review new work daily and update the date when the catalog changes.

## Contribute

Open an issue or pull request with the creator's original post or repository, the exact model, and any live, source, or recording links. Say whether the author named the model, showed the model ID, or inferred a preview route. If the source has a license, note whether it covers code, art, and audio. When a comparison uses one prompt, link to it if the creator has shared it.
