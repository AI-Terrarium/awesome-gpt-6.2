# Community gallery

[← Awesome GPT-6.2](README.md) · **English** · [简体中文](COMMUNITY.zh-CN.md)

The first section collects work shared after OpenAI’s November 17 announcement. Later sections include prelaunch reports. Rows labeled **reported** preserve the creator's model claim. **Routing uncertain** means the creator inferred or questioned the checkpoint. A recording shows the result. A live link opens the work. Where the author describes a simulation, this catalog covers the visual demo.

[After launch](#after-launch) · [Art and animation](#illustration-animation-and-design) · [Playable](#playable) · [3D worlds](#3d-worlds-and-procedural-scenes) · [Motion and simulation](#visual-simulation-and-motion) · [Games and comparisons](#game-prototypes-and-comparisons)

## After launch

| Work | Model | What the author shared |
| --- | --- | --- |
| Birth of a Sun · u/GapNew4766 | Astra 6.2 and an Astra + Qwen 3.8 workflow | Two recordings from the same brief for a single HTML short. Compare how the runs handle an eclipse, stellar ignition, and the orbital scene. [Creator’s post](https://www.reddit.com/r/ChatGPTPro/comments/1xyty9y/gpt62_astra_built_the_same_3d_scene_for_162/) |
| Three.js Eval gallery · u/k1rd | Sol 6.2 High · creator-reported | Browse scenes made from the same fixed prompts used for other models. The author reports that all scenes run, with one repair, but no blind votes or rank at posting. [Gallery](https://threejseval.com/models/gpt-6.2-sol-high) · [Creator's setup and results](https://www.reddit.com/r/OpenAI/comments/1xz037w/gpt62_sol_results_on_a_standard_threejs_eval_16/) |
| Hearth family command center · Amanda Caswell | Astra 6.2 · creator-reported | A household dashboard joining calendars, meals, groceries, and chores. [November 18 prompt and screenshot](https://www.tomsguide.com/ai/chatgpt/i-tested-chatgpts-new-gpt-6-2-astra-with-one-prompt-and-built-a-website-id-actually-use). The author reports saved changes; no public build or source is linked. |
| Three-task visual coding comparison · u/Fresh-Resolution182 | Astra 6.2 · creator-reported | One post compares a Three.js platformer, an interactive jet-engine lesson with a throttle slider and live readouts, and a 3D motion piece. The author reports $0.13 for the game, $0.14 for the lesson, and $0.09 for the motion run; these are creator-reported run costs, not API list prices. [Creator post, video, prompts, and run table](https://www.reddit.com/r/ArtificialInteligence/comments/1y16hqw/gpt62_astra_vs_claude_fable_52_on_3_real_creator/) |
| Caffeine, animated in code · u/Fresh-Resolution182 | Astra 6.2 vs Fable 5.2 · creator-reported | A timed, frame-addressable HTML explainer animates caffeine blocking adenosine receptors. The creator reports a $0.12 Astra run; this is a reported run cost, not an API list price. [Creator's comparison, prompt, and recording](https://www.reddit.com/r/ArtificialInteligence/comments/1y058uq/fable_52_vs_gpt62_astra_wrote_the_same_explainer/) |
| 2.5D endless forest game · u/FilipeDM | Mixed: Astra 6.2 and GPT Image 2.6 · creator-reported | Astra turned the creator's generated sprites into a playable side-view game; the post says the map is endless and notes that enemies are not yet implemented. [Creator's post and recording](https://www.reddit.com/r/aigamedev/comments/1y0crgm/gpt_image_26_gpt_astra_62/) |
| 100 HTML visual studies · MiaAI Lab | Astra 6.2 · repository-reported | A searchable gallery of self-contained studies, each paired with its prompt and a rendered preview. [Public repository and gallery](https://github.com/MiaAI-Lab/GPT-6.2-Astra-100-HTML-Files) · [Creator-made thumbnails](https://github.com/MiaAI-Lab/GPT-6.2-Astra-100-HTML-Files/tree/main/thumbs) |
| 100 Sol HTML visual studies · MiaAI Lab | Sol 6.2 · repository-reported | A separate collection from the Astra set above: 100 single-file works with prompts and previews. Night Pollinators uses a movable UV lens to reveal an invented flower’s markings. [Gallery](https://MiaAI-Lab.github.io/GPT-6.2-Sol-100-HTML-Files/) · [Source and prompts](https://github.com/MiaAI-Lab/GPT-6.2-Sol-100-HTML-Files). |
| Limon animation comparison · Avenox | Mixed: Astra 6.2 Extra High, with and without ImageGen · creator-reported | Two silent 30-second workshop stories from the November 17 stream: one uses SVG/SMIL; the other animates six generated images on Canvas. [Build notes](https://github.com/avenoxai/astra-notlari/tree/main/testler/03-limon-karsilastirmasi) · [SVG source](https://github.com/avenoxai/astra-notlari/blob/main/yayin-2026-11-17/09-limon-svg-kod/sonuc/limon.svg). The image-based version has screenshots only. |
| Necrolord skeleton animation · u/AC-Daniel | Astra 6.2 in Codex · creator-reported | Improves animation on an existing Unity skeleton prefab with about 20 sprite cutouts and hand-made animations as context. [Creator recording and discussion](https://www.reddit.com/r/codex/comments/1y3dzx9/i_was_kind_of_disapointed_with_gpt_astra_62_but/). The author reports weaker results on other prefabs; this credits the animation work, not the whole game. |
| Dragon attack: code versus video · u/Fresh-Resolution182 | Astra 6.2 · creator-reported | Astra wrote one Three.js file for a dragon flying over a town; the creator recorded it frame by frame in Chrome and compared it with a separate Seedance 2.5 video using the same scene and camera brief. [Creator’s comparison and recording](https://www.reddit.com/r/ArtificialInteligence/comments/1y63o7y/can_a_language_model_make_a_better_video_than_a/). The Astra cost in the post is an estimate; no public code or playable build is linked. |
| Gary Busey in SVG · BuseyBench | Sol 6.2 · site-reported | A vector portrait from a November 17 no-web run, with a rendered preview and downloadable SVG. Compare the Astra output from the same brief. [Sol run, prompt, and SVG](https://www.buseybench.com/runs/run-gpt-6-2-sol-openrouter-1794944837949-i6npp) · [Astra comparison](https://www.buseybench.com/runs/run-gpt-6-2-astra-openrouter-1794944827321-z6qcj). The site’s ratings come from AI judges. |
| Museum dinosaur short · u/Minute_Razzmatazz914 | Mixed: GPT-6.2 Astra in Codex and GPT Image 2.5 · creator-reported | A 52-second Blender short built from museum reference photos. The creator credits Astra with the scene Python, model rigging, animation, materials, lighting, and cameras; GPT Image 2.5 made reference views and QR-sequence artwork. Resolve/Fusion finishing, local rendering, and sourced audio are also part of the workflow. [Creator's post and short](https://www.reddit.com/r/TopologyAI/comments/1y5ihd4/i_directed_a_blender_short_with_gpt_astra_62/). |
| The coastal commute · aufkrawall | Astra 6.2 x-high in Codex · creator-reported | A pelican pedals through a coastal scene in an animated SVG, following the repository's single-file HTML brief. [Hosted HTML](https://aufkrawall.github.io/pelican/gpt62astraxhighcodex.html) · [Source](https://github.com/aufkrawall/pelican/blob/main/gpt62astraxhighcodex.html) · [Shared brief and model labels](https://github.com/aufkrawall/pelican). No project reuse license was found. |
| Pelican night ride · aufkrawall | Sol 6.2 x-high in Codex · creator-reported | A dark-teal take on the same cycling-pelican SVG brief. [Hosted HTML](https://aufkrawall.github.io/pelican/gpt62solxhighcodex.html) · [Source](https://github.com/aufkrawall/pelican/blob/main/gpt62solxhighcodex.html) · [Other model outputs](https://github.com/aufkrawall/pelican). Each model has its own output file. |
| SVG characters with lighting · u/Desperate_Horror | Astra 6.2 · creator-reported | Fantasy RPG characters shared November 25: Python-written SVGs rigged and animated in Godot, with idle, walk, run, and death cycles. SVG outlines also drive normal maps for adjustable lighting. [Creator recording, prompt, and tool notes](https://www.reddit.com/r/aigamedev/comments/1y4ktnq/i_asked_for_some_vector_art_i_was_impressed_by/). No public source or playable build is linked. |
| F-35B flight prototype · u/L0rdCha0s | Mixed: Astra 6.2, with later GPT-6 Pro research · creator-reported | Recordings of a Three.js flight prototype, with cockpit and engine effects added in follow-ups. The creator credits swisstopo terrain, a modified FlightGear aircraft, and Codex-controlled Blender. [Creator recordings and workflow](https://www.reddit.com/r/vibecoding/comments/1y5xzhf/had_some_codex_credits_left_over_for_the_day_this/). No verifiable public repository or playable link is supplied in the thread. |
| ViaX Android browser · Wakab4 | Sol 6.2 · repository-reported | A Kotlin WebView browser with QR zoom, userscripts in nested frames, site-data controls, and proxy configuration. [Source and creator’s model credit](https://github.com/Wakab4/ViaX) · [Features and screenshots](https://github.com/Wakab4/ViaX/blob/main/README.en.md). Android project source; no project reuse license was found. |
| Orlo R1 vector design · u/aintnoplanetx | Sol 6.2 High · creator-reported | Sol drew an editable SVG landing page for a fictional pocket recorder and four-track tape synth. The creator gave Sol, Opus 5.5, and Gemini 4 Neon the same brief and reports making no manual edits. [Sol canvas and replay](https://pimvizo.com/canvas/?c=c0933e3e796e1e22bb39de72b2b28406) · [Creator's prompt, recording, and comparison](https://www.reddit.com/r/OpenAI/comments/1yimbzo/blind_design_test_gpt62_sol_vs_opus_55_vs_gemini/) |
| Seed Bench Press · KostiKoNeuro | Astra 6.2 · creator-reported | A hamster kicks its feet as its glasses slip, then hoists a sunflower seed overhead in a 7.6-second SVG loop. [Animation and prompt](https://kostikoneuro.github.io/astra-6-2-solo/1-svg/?lang=en) · [SVG source](https://github.com/KostiKoNeuro/astra-6-2-solo/tree/main/1-svg) |
| The Octopus Pianist · KostiKoNeuro | Sol 6.2 · creator-reported | Seven arms play the keys while the eighth works the sustain pedal in an eight-second SVG loop. [Animation and prompt](https://kostikoneuro.github.io/gpt-6-2-sol-solo/1-svg/?lang=en) · [SVG source](https://github.com/KostiKoNeuro/gpt-6-2-sol-solo/tree/main/1-svg) |
| Amber Sound · DarthJML | Astra 6.2 · creator-reported | A red sail crosses a Norwegian fjord in morning light. Astra drew the scene with Canvas 2D. [Live](https://darthjml.github.io/viking-fjord-bench/scenes/gpt-6.2-astra.html) · [HTML](https://github.com/DarthJML/viking-fjord-bench/blob/main/scenes/gpt-6.2-astra.html) · [Run notes](https://github.com/DarthJML/viking-fjord-bench) |
| Iron Tide · DarthJML | Sol 6.2 · creator-reported | For the same longship brief, Sol used WebGL to animate the oars and reflect the cliffs in the water. [Live](https://darthjml.github.io/viking-fjord-bench/scenes/gpt-6.2-sol.html) · [HTML](https://github.com/DarthJML/viking-fjord-bench/blob/main/scenes/gpt-6.2-sol.html) · [Run notes](https://github.com/DarthJML/viking-fjord-bench) |
| Alder Pass · calcutter | Sol 6.2 · creator-reported | Survive five minutes in a top-down Phaser game. Break crates with a shovel and search the torchlit village for supplies. [Play](https://calcutter.github.io/opg/sol-6.2/) · [Source](https://github.com/calcutter/opg/tree/main/sol%206.2) · [Model comparison](https://github.com/calcutter/opg) |
| Stop-motion figure · u/Evgeniiyyy | Sol 6.2 High · creator-reported | A figure peeks in, waves and winks. Working from one reference image in Blender, Sol used shape keys for the eyes and Grease Pencil for the effects. [Recording and workflow](https://www.reddit.com/r/codex/comments/1xzr1gr/gpt_62_sol_high_stopmotion_animation_in_blender/) |
| Six Blender MCP experiments | Mixed · Hydrogen prompts and Astra 6.2 builds · creator-reported | The creator tested how damping affects the bounce of a blob of slime, then tried winding a tourbillon watch and inspecting its parts in an exploded view. [Creator’s test notes](https://www.reddit.com/r/OpenAI/comments/1xzlivx/i_tested_gpt_62_astra_on_6_different_3d_builds/) |
| Mechfront · suntehnik | Sol 6.2 · creator-reported | Type an order to change a robot’s armor or weapon. Check the cost before sending the design to the factory. The creator kept both the first build and the revision. [Live](https://iron-ai-rts-model-bench.web.app/games/gpt-sol-codex/index.html) · [Both versions](https://github.com/suntehnik/iron-ai-rts-model-bench/tree/main/implementations/gpt-sol-codex) |
| Spillway Run · KostiKoNeuro | Astra 6.2 · creator-reported | Time a putt across the drawbridge or take the longer route around the basin. [Course and prompt](https://kostikoneuro.github.io/astra-6-2-solo/4-minigolf/?lang=en) · [Source](https://github.com/KostiKoNeuro/astra-6-2-solo/tree/main/4-minigolf/game) |
| Tideline · KostiKoNeuro | Sol 6.2 · creator-reported | On Sol’s mini-golf course, aim down the boost lane as the floodgate opens. If the gate closes, the ball bounces back. [Course and prompt](https://kostikoneuro.github.io/gpt-6-2-sol-solo/4-minigolf/?lang=en) · [Source](https://github.com/KostiKoNeuro/gpt-6-2-sol-solo/tree/main/4-minigolf/game) |
| Pip the taskbar raccoon · KostiKoNeuro | Mixed · Astra 6.2 + GPT Image · creator-reported | This Windows pet pulls out a spyglass when you copy a link and an abacus when you copy a number. GPT Image drew the nine poses. [Creator’s demo](https://kostikoneuro.github.io/astra-6-2-solo/3-desktop-pet/?lang=en) · [C# source](https://github.com/KostiKoNeuro/astra-6-2-solo/tree/main/3-desktop-pet/source) |
| Pip the taskbar fox · KostiKoNeuro | Mixed · Sol 6.2 + GPT Image · creator-reported | Toss the fox across the Windows desktop. It strikes different poses in midair and on landing. GPT Image drew the 13 sprites. [Creator’s demo](https://kostikoneuro.github.io/gpt-6-2-sol-solo/3-desktop-pet/?lang=en) · [C# source](https://github.com/KostiKoNeuro/gpt-6-2-sol-solo/tree/main/3-desktop-pet/source) |

<a href="https://iron-ai-rts-model-bench.web.app/games/gpt-sol-codex/index.html"><img src="https://raw.githubusercontent.com/suntehnik/iron-ai-rts-model-bench/5bcd2037227cfc54598e2af085387e031c36fc19/public/previews/gpt-sol-codex.png" alt="Mechfront factory and robot design panel" width="410"></a>

<a href="https://kostikoneuro.github.io/astra-6-2-solo/4-minigolf/?lang=en"><img src="https://kostikoneuro.github.io/astra-6-2-solo/4-minigolf/game/my-hole.svg" alt="Spillway Run course plan with a timed drawbridge" width="320"></a>
<a href="https://kostikoneuro.github.io/gpt-6-2-sol-solo/4-minigolf/?lang=en"><img src="https://kostikoneuro.github.io/gpt-6-2-sol-solo/4-minigolf/game/my-hole.svg" alt="Tideline course plan with a pier and a seawall" width="320"></a>

<a href="https://kostikoneuro.github.io/astra-6-2-solo/3-desktop-pet/?lang=en"><img src="https://kostikoneuro.github.io/astra-6-2-solo/media/t3.jpg" alt="Pip’s raccoon field guide and clipboard reactions" width="320"></a>
<a href="https://kostikoneuro.github.io/gpt-6-2-sol-solo/3-desktop-pet/?lang=en"><img src="https://kostikoneuro.github.io/gpt-6-2-sol-solo/media/t3.jpg" alt="Pip the fox on a Windows desktop" width="320"></a>

<a href="https://calcutter.github.io/opg/sol-6.2/"><img src="https://raw.githubusercontent.com/calcutter/opg/7c2e11d8dad6fc050f7ea036d1c3ce8cac212f52/sol%206.2/opg.png" alt="Alder Pass village at night with a torchlit path and a countdown to sunrise" width="400"></a>

<a href="https://kostikoneuro.github.io/astra-6-2-solo/1-svg/?lang=en"><img src="https://kostikoneuro.github.io/astra-6-2-solo/media/t1.jpg" alt="Hamster in glasses lifting a striped sunflower seed" width="270"></a>
<a href="https://kostikoneuro.github.io/gpt-6-2-sol-solo/1-svg/?lang=en"><img src="https://kostikoneuro.github.io/gpt-6-2-sol-solo/media/t1.jpg" alt="A smiling octopus at a purple grand piano" width="270"></a>

<a href="https://github.com/Wakab4/ViaX"><img src="https://raw.githubusercontent.com/Wakab4/ViaX/8da14b7d8bdefe39f07dd0d0be1810c4a2d1d4d4/docs/images/settings-categories.png" alt="ViaX creator’s settings screenshot, with scripts, proxy, privacy, and data categories" width="180"></a>

<a href="https://MiaAI-Lab.github.io/GPT-6.2-Sol-100-HTML-Files/"><img src="https://raw.githubusercontent.com/MiaAI-Lab/GPT-6.2-Sol-100-HTML-Files/5fc32da5b8700fe6e575657d4c37dd7359bd7218/thumbs/004-night-pollinators.jpg" alt="Night Pollinators: a movable lens reveals imagined UV markings on a flower" width="480"></a>

<a href="https://www.tomsguide.com/ai/chatgpt/i-tested-chatgpts-new-gpt-6-2-astra-with-one-prompt-and-built-a-website-id-actually-use"><img src="https://cdn.mos.cms.futurecdn.net/uZ7a46fApaQChpifaFz9k7.jpg" alt="Hearth household dashboard shown in Amanda Caswell’s test" width="480"></a>

<a href="https://github.com/avenoxai/astra-notlari/tree/main/testler/03-limon-karsilastirmasi"><img src="https://raw.githubusercontent.com/avenoxai/astra-notlari/main/yayin-2026-11-17/09-limon-svg-kod/sonuc/kare-22sn.jpg" alt="Limon SVG animation at 22 seconds, from the creator’s recording" width="480"></a>

<a href="https://www.reddit.com/r/TopologyAI/comments/1y5ihd4/i_directed_a_blender_short_with_gpt_astra_62/"><img src="https://external-preview.redd.it/i-directed-a-blender-short-with-gpt-astra-6-2-v0-MDF5amd2b25udN?auto=webp&amp;crop=smart&amp;format=pjpg&amp;s=288bab1de7e3f5aafba85076761d4038a02772f7&amp;width=640" alt="Creator poster showing a dinosaur skeleton revealed in a museum hall" width="480"></a>

<a href="https://www.buseybench.com/runs/run-gpt-6-2-sol-openrouter-1794944837949-i6npp"><img src="https://khrpvcypgryhnhkojtze.supabase.co/storage/v1/object/public/artifacts-public/runs/run-gpt-6-2-sol-openrouter-1794944837949-i6npp/artifact-run-gpt-6-2-sol-openrouter-1794944837949-i6npp-thumb.png?v=87d9589f26" alt="BuseyBench’s rendered preview of the Sol SVG portrait: blond hair, blue eyes, and a broad smile" width="240"></a>

## Illustration, animation, and design

These recordings and images are creator-attributed or creator-reported comparisons from before the public launch.

| Work | Model | What to see |
| --- | --- | --- |
| Moonlit pixel-art town · @SahilPanhotra | Sol | An animated town with cherry blossoms and rippling reflections. The creator says it was made in code. [Recording](https://x.com/SahilPanhotra/status/2119461852426219747) |
| BMX lion · @SahilPanhotra | Sol | A lion juggles while cycling through four seasons. [Recording](https://x.com/SahilPanhotra/status/2119458278115835912) |
| Code-drawn portrait pair · @marcthecreatorr | Sol | Two portraits described as drawn entirely in SVG. The post includes the prompt and images. [Original post](https://x.com/marcthecreatorr/status/2119466616693850352) |
| Painting a portrait · @Ananth7e | Sol | The model paints a portrait of Sam Altman in real time. [Recording](https://x.com/Ananth7e/status/2119482362614677566) |
| Single-file web design challenge · @Stargridcompass | Sol vs Opus 5.5 | Two takes on a page people would want to screenshot. The creator gives both models the same brief and rules. [Comparison](https://x.com/Stargridcompass/status/2119743048364277820) |
| Animated model introduction · @GulaGala001 | Astra | A creator's animated concept for announcing GPT-6.2 Astra. [Recording](https://x.com/GulaGala001/status/2116921245296132479) |
| Fantasy town in pixel art · @notjazii | Astra vs GPT-6 Astra | The same prompt run in Codex and Devin, with different tooling between runs. [Comparison](https://x.com/notjazii/status/2117323835364245744) |

## Playable

| Work | What to try | Model evidence and links |
| --- | --- | --- |
| The Snow Post · @nelia | Explore a snowy station, change the view, and open a letter. | Astra, routing uncertain. The author said the new version did not appear in their usage history. [Live HTML](https://yukino-snowletter-halt.atonelia.chatgpt.site/) · [Creator's post and prompt](https://linux.do/t/topic/3117060#post_10) |
| Childhood Rug Racer · @noclipepe | Drive a miniature car on a play rug. | Mixed. Creator reports Sol for race logic and rival AI, and Fable 5.2 for graphics, physics, and integration. [Live](https://noclipepe.pages.dev/rug/) · [Creator post](https://x.com/noclipepe/status/2120107337650155798) |
| Undertow FM · Thweki | A Chinese-language pixel side-scroller, with a workshop and radio-themed tutorial. | Astra test artifact, uploader-reported; no generation transcript. [Source and port notes](https://github.com/Thweki/undertow-fm) · [Desktop-browser preview](https://page.thweki.com:8443/undertow-fm/). The web port includes later compatibility changes. The uploader’s check did not finish the tutorial; no license for the game’s own code or art was found. |

<a href="https://github.com/Thweki/undertow-fm"><img src="https://raw.githubusercontent.com/Thweki/undertow-fm/main/docs/browser-review/gameplay-movement.png" alt="Undertow FM workshop with the tutorial still in progress" width="480"></a>

## 3D worlds and procedural scenes

[Meridian Sound Racing](README.md#3d--astra-62) is OpenAI’s Astra 6.2 city racer, with vehicle selection and sprint or Grand Prix events.

[Fini’s Perihelion and Ashen Reach](README.md#3d--astra-62) include creator-published prompts, source, and hosted builds; Perihelion also has a [Sol build](README.md#3d--sol-62) from the same brief. These are creator-reported prelaunch tests with unverified model routing.

Browse the full preview galleries on the homepage for [Astra 6.2](README.md#3d--astra-62) and [Sol 6.2](README.md#3d--sol-62).

## Visual simulation and motion

| Work | What to see | Reported model and source |
| --- | --- | --- |
| Motion test · @BreezeOg1 | Beat-synced transitions, camera movement, and glitch effects. The workflow uses reference footage, character assets, and audio. | [Sol](https://x.com/BreezeOg1/status/2119495488445497489) |
| Only Four Jobs? · @yuchenz79260729 | A coded short with Swift rendering, a Python-generated score, and local voice. | [Sol, routing uncertain](https://x.com/yuchenz79260729/status/2122391206386925698) |
| Fieldwork · CmdBench | Adjust wind and fuel in a Canvas 2D campfire set in an alpine clearing. A field guide explains what each control does. | Astra 6.2 Max · creator-reported. [Live build and run details](https://cmdbench.com/one-prompt/fire-smoke/gpt-6.2-astra-max/) |
| Emberfield · CmdBench | Tend a moonlit campfire with the same controls. Pause and step through the motion of the smoke. | Sol 6.2 Max · creator-reported. [Live build and run details](https://cmdbench.com/one-prompt/fire-smoke/gpt-6.2-sol-max/) |

CmdBench ran each GPT-6.2 model once on December 1 with the same prompt. Based on Codex CLI token counts and API list prices, it estimated $3.99 for Astra and $1.22 for Sol. [Shared prompt and run measurements](https://cmdbench.com/one-prompt/fire-smoke/#build-measurements)

<a href="https://cmdbench.com/one-prompt/fire-smoke/gpt-6.2-astra-max/"><img src="https://cmdbench.com/one-prompt/fire-smoke/gpt-6.2-astra-max-480.webp" alt="Fieldwork, Astra’s campfire in an alpine clearing" width="300"></a>
<a href="https://cmdbench.com/one-prompt/fire-smoke/gpt-6.2-sol-max/"><img src="https://cmdbench.com/one-prompt/fire-smoke/gpt-6.2-sol-max-480.webp" alt="Emberfield, Sol’s stone-ringed campfire beside a lake under a full moon" width="300"></a>

## Game prototypes and comparisons

| Work | What the recorded demo shows | Reported model and original post |
| --- | --- | --- |
| Play-rug race comparison · @noclipepe | The same rug and prompt tested for racing mechanics and looks. This is the earlier comparison that informed the mixed game above. | [Sol and Fable 5.5, routing reported](https://x.com/noclipepe/status/2119728047754547326) |
| Coded animation comparison · @vikktorrrre | A creator's comparison of two results from the same prompt. | [Sol and Opus 5.5, routing reported](https://x.com/vikktorrrre/status/2119473712751649201) |

## More places to look

- The [OpenAI Games Showcase](https://developers.openai.com/showcase/games) and [OpenAI Website Showcase](https://developers.openai.com/showcase/websites) include multiple model generations. Check the model on the individual project page.
- SandBase's [Astra list](https://github.com/sandbase-lab/awesome-gpt-6-2-astra) and [Sol list](https://github.com/sandbase-lab/awesome-gpt-6-2-sol) collect creator recordings, many of them captured from generated HTML.
- @cheercheung's [Astra examples](https://github.com/cheercheung/awesome-gpt-6-2-astra-guide-and-use-cases) and [Sol examples](https://github.com/cheercheung/awesome-gpt-6-2-sol-use-cases) help trace social posts, recordings, and briefs.
- Model labels in these discovery lists sometimes conflict with creators' posts. For example, [Mallow Catch's creator](https://x.com/RenaRoze_doll/status/2118310499213312478) credits Opus 5.5 despite mentioning GPT-6.2 in the same post. A model mentioned alongside a demo can be unrelated to how it was built.
