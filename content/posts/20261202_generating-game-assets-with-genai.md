---
title: "Generating Game Assets with GenAI: 3D Models, Music and Sound Effects"
date: 2026-12-03
draft: false
description: "Using generative AI for game assets in 2026: 3D models, textures, music and sound effects, what still needs manual cleanup, and the license traps."
summary: "You can now type a sentence and get a textured 3D model, a looping battle theme or a door creak. What comes out is rarely ready to ship. Here is what the tools actually produce, what you still have to do by hand, and the license and copyright traps for each kind of asset."
tags: ["gamedev", "ai", "generative ai", "3d", "music", "audio", "sound design", "blender", "indie games"]
---

A small game needs a lot of stuff. Even a modest 3D indie title has hundreds of props, a few dozen characters and creatures, textures for all of them, an hour or more of music and a few hundred sound effects. For a solo developer or a three-person team, assets, not code, are usually what limits the scope.

Generative AI promises to close that gap: type "rusty medieval lantern" and get a textured model, type "tense dungeon exploration, low strings, loopable" and get a track. In late 2026 that promise is partly real. The tools are good enough to change how a small team works, and not yet good enough to remove the artist from the loop.

This post walks through the asset types where GenAI is most usable today: **3D models**, **textures**, **music** and **sound effects**. For each one: how the tools work, which ones exist, what the output looks like, what you still have to fix, and what the license lets you do with it.

## Where GenAI fits in an asset pipeline

A traditional 3D asset goes through roughly these steps: concept art → blockout → high-poly sculpt → retopology to a low-poly mesh → UV unwrapping → baking normal maps → texturing → rigging and animation (for characters) → engine import with LODs and collision.

Generative tools currently attack the pipeline at a few specific points:

- **Concept**: image generators produce reference images and turnarounds in seconds.
- **Mesh + texture**: image-to-3D models collapse sculpt, retopo, UVs and texturing into one step, with mixed results.
- **Materials**: diffusion models generate tileable textures, and other tools derive normal and height maps from them.
- **Rigging**: some services auto-rig humanoids and quadrupeds.
- **Audio**: music and sound effect generators replace stock libraries and, for some projects, a composer.

Everything between those points, such as fixing topology, hitting a polygon budget, making a set of assets look like they belong to the same game, still falls to a human. Keep that in mind while reading the rest: GenAI produces *drafts*, and how useful a draft is depends on how cheaply you can turn it into a finished asset.

## 3D models

### How image-to-3D works

Almost every current 3D generator works the same way: **text → image → 3D**. Text-to-3D models exist, but the strong ones first generate (or ask you for) a reference image, ideally a clean, centered object on a plain background, and then lift that image into 3D.

The lifting usually happens in two stages:

1. **Shape**: a diffusion or flow-matching model generates the geometry, typically as a latent 3D representation (sparse voxels, a signed distance field or a point-based latent) that is then converted to a triangle mesh.
2. **Texture**: a second model paints the surface, often by generating several views of the object consistent with the reference image and projecting them back onto the mesh. Better models output **PBR materials** (base color, roughness, metallic, normal), not just a single color texture.

Image quality in, mesh quality out. A blurry, cluttered or oddly lit reference image gives you a blurry, cluttered, oddly lit model.

### The tools

**Open weights you can run yourself:**

- **TRELLIS.2** (Microsoft, December 2025) is a 4-billion-parameter image-to-3D model built on a sparse voxel representation Microsoft calls O-Voxel, producing PBR-textured meshes at resolutions up to 1536³.[^1] Code and weights are public under the MIT license, which makes it the least complicated option legally.[^2] According to the README, the code is only tested on Linux and needs an NVIDIA GPU with at least 24 GB of memory.[^3]
- **Hunyuan3D 2.1** (Tencent, June 2025) was the first release in its family to open-source its training code along with the weights, and it adds a PBR texture model.[^4] It is good and widely integrated (ComfyUI, Blender add-ons), with one big catch: its Community License opens by stating that it does not apply in the EU, the UK or South Korea, and defines the licensed territory as worldwide excluding those three.[^5] For me here in Germany, and for anyone else in the EU, the UK or South Korea, that rules it out. Tencent's newer versions (3.0 and 3.1) are only available as a hosted service and API, without open weights.[^6]
- **Cube 3D** (Roblox, March 2025) is a 1.8B-parameter text-to-mesh model trained on 1.5 million 3D assets, released alongside Roblox's in-engine generation tools.[^7] The weights and inference code are public, but under a *research-only* RAIL license that limits use to academic and research purposes,[^8] so it is a model to tinker with, not one to build a commercial game on. In May 2026 Roblox added CubePart to the repository, which generates an object as a set of named parts.[^9]

**Hosted services:**

- **Meshy** (Meshy-6, released January 2026)[^10] and **Tripo** (v3.1) are the two best-known commercial services aimed specifically at game developers. Both wrap generation in a web UI with credits, and both offer **auto-rigging** that detects a humanoid or quadruped and generates a skeleton with skin weights.[^11] Tripo puts more emphasis on retopology, letting you choose triangle or quad output with a polygon target.[^12] An independent review of Tripo 3.1 reports that its auto-rigs deform badly past roughly 30 degrees of joint rotation,[^13] so treat auto-rigs as a starting point for background characters, not heroes.
- Tencent's **Hunyuan 3D 3.1** is available through its own studio and through API aggregators like Replicate.[^6]

### What you get vs. what a game needs

Generate a "wooden treasure chest" with any of the above and you will get something that looks great in the preview viewer. Import it into Godot or Unreal and the problems show up:

| Game engines want | Generators typically give you |
| --- | --- |
| A polygon budget (a few hundred to a few thousand triangles for a prop) | Dense triangle soup, often 100k+ faces |
| Clean edge loops where things bend | Uniform, unstructured triangles |
| Efficient UVs, ideally sharing a texture atlas | Auto-generated UV islands with wasted space |
| Neutral albedo, so the engine's lighting does the shading | Shadows and highlights "baked" into the color texture |
| Separate parts (a lid that opens, a door that swings) | One fused, watertight blob |
| Consistent scale, pivot and orientation | Arbitrary scale, pivot at the bounding box center |
| A consistent art style across the whole game | Each asset in whatever style the reference image had |

The baked lighting row might seem to contradict the PBR maps praised above. It doesn't: even generators that output separate roughness, metallic and normal maps tend to leak ambient occlusion and directional highlights into the base color map, because they learned it from photos and renders that contain them. The result looks great in the preview and wrong as soon as your engine lights it from a different direction.

None of these are blockers, but they all cost time. The realistic workflow in 2026 looks like this:

1. **Make the reference image deliberately.** Generate or draw it in your game's style: plain background, even, flat lighting, front or three-quarter view. Reusing the same style prompt or style reference keeps the set consistent. Flat lighting in the reference also means less lighting baked into the texture later.
2. **Generate several candidates** and pick the cleanest shape. Ignore texture quality at this point; geometry is harder to fix.
3. **Retopologize.** Keep the generated mesh as your high-poly source and build a low-poly mesh over it. For static props, Blender's Decimate modifier or the service's own remesher is usually enough. For anything animated, do a proper quad retopo (by hand or with a tool like Quad Remesher). Then UV-unwrap the low-poly mesh. Don't move, rotate or rescale either mesh from here until baking is done, or the bake will project onto the wrong surface.
4. **Re-texture.** Bake normals, ambient occlusion and the generated colors from the high-poly onto your low-poly mesh. Then remove the baked-in lighting from the color map: dedicated de-lighting tools (Substance 3D Sampler's Delight filter, Agisoft De-Lighter) or a few compositing nodes in Blender do most of the work, so you don't have to paint out shadows by hand. If the generated colors are poor, discard them entirely and texture the low-poly mesh from scratch in Substance Painter or with Blender's procedural materials, still using the generated shape.
5. **Split parts** that need to move, set the pivot, apply scale and export.
6. **Build LODs and collision** in the engine as usual.

For a background prop, this can take 15 minutes instead of two hours. For a hero character, the cleanup can take as long as modeling it properly, and the result is often worse. That is the main practical rule: **use generated 3D for the things players walk past, not the things they stare at.**

## Textures

Textures are where GenAI is most mature and least controversial in practice. There are two separate jobs here:

**Generating the color texture.** Any capable image model can produce a **tileable** material (stone, bark, fabric, rust) if you ask for a seamless, flat-lit, top-down texture. Check the seams by tiling it 3×3 in an image editor before you use it. Most image tools also have an "offset" filter that moves the seams to the center so you can paint them out.

**Deriving the PBR maps.** A color texture alone isn't a material; you also want normal, height and roughness maps. Two free, open-source tools do this from a single image:

- **Materialize** (Bounding Box Software) is a standalone Windows tool that turns photos into full PBR material sets (height, normal, metallic, smoothness, edge and occlusion maps), licensed under GPL-3.0.[^14]
- **DeepBump** is a Blender add-on and command-line tool that uses a neural network to predict normal and height maps from a single picture, also GPL-3.0.[^15] GPL covers the tools themselves, not the textures you make with them.

One trap: both tools *guess* height from shading. If the source image is lit from an unusual direction, raised bricks can come out as dents and the normal map will look inverted in the engine. Flat-lit source images avoid most of this, and some texture generators can output height and normal maps directly, which skips the guessing.

The same style caveat as for 3D applies: a game whose textures come from twenty unrelated prompts looks like it. Fix a style prompt (or a style reference image) early and reuse it for the whole set.

## Music

### The tools

AI music has gone through a legal upheaval in the last year, and that shapes which tools you can actually use for a commercial game.

- **Suno** settled with Warner Music Group in November 2025 and agreed to replace its models with licensed ones.[^16] It did so with **v6** in September 2026, a suite trained from scratch on data that includes licensed material from Warner, BMG and Believe. All older models were retired. There is a paid flagship (v6), a paid experimental variant (v6-wild) and a free v6-mini.[^17] The important change for game developers is downloads: free-tier songs can be played and shared but no longer downloaded, Pro subscribers get 20 downloads per month, and trial downloads are explicitly not eligible for commercial use.[^18] Suno has not disclosed exactly which catalogs v6 was trained on.[^17]
- **Udio** settled with Universal (October 2025) and Warner (November 2025) and is rebuilding itself as a licensed platform.[^19] The catch: creations on the new platform are meant to live inside a "walled garden" and cannot be exported or distributed elsewhere, enforced with stream encryption, watermarking and fingerprinting.[^20] For game soundtracks, which by definition have to ship inside your game, that rules it out.
- **Eleven Music** (ElevenLabs, August 2025) launched with licensing deals with Merlin and Kobalt for training data and markets its output as cleared for commercial use.[^21] Read the plan terms carefully: what is cleared depends on your subscription tier, and some use cases, such as larger game studios, need an enterprise agreement.
- **ACE-Step 1.5** (weights released in January 2026, paper in February) is the strongest open model for full songs. It runs locally, generates quickly on consumer GPUs and is released under the MIT license.[^22] Quality is a step below Suno v6 but more than good enough for background music, and nothing leaves your machine.

### What game music needs

Most music generators are built to produce *songs*: an intro, verses, a chorus, an ending, about three minutes long. Game music has different requirements:

- **Seamless loops.** An exploration track may play for 40 minutes. It has to loop without an audible seam, which means no fade-out and no song-like ending.
- **Stems and layers.** Adaptive music fades instruments in and out with the game state: drums when combat starts, strings when health is low. That needs separate stems, all in the same tempo and key.
- **Consistency.** A soundtrack needs recurring motifs and a coherent instrument palette across 20 tracks. Generators produce each track from scratch.
- **Not distracting.** Good game music sits under the gameplay. Generators are optimized for tracks that sound impressive on first listen, which is often too busy.

### A practical workflow

- **Prompt for instrumentals** and say "loopable", "no intro, no outro", "ambient underscore".
- **Normalize loudness first, on the full generated file.** Every track in the soundtrack should sit at the same loudness so they don't jump in volume. Use two-pass, linear normalization: ffmpeg's `loudnorm` filter in its default single-pass mode applies a gain that changes over time, so if you run it on a finished loop, the start and end of the file can end up at different levels and the seam clicks or dips. The first pass measures the file:

  ```sh
  ffmpeg -i battle.wav -af loudnorm=I=-16:TP=-1.5:LRA=11:print_format=json -f null -
  ```

  The second pass feeds the measured values back in and applies one constant gain:

  ```sh
  ffmpeg -i battle.wav -af "loudnorm=I=-16:TP=-1.5:LRA=11:\
  measured_I=-24.3:measured_TP=-6.1:measured_LRA=7.2:measured_thresh=-34.8:\
  offset=0.4:linear=true:print_format=summary" battle_norm.wav
  ```

  Replace the five `measured_*`/`offset` numbers with the `input_i`, `input_tp`, `input_lra`, `input_thresh` and `target_offset` values from the first pass. Check that the summary says `Normalization Type: Linear`: if reaching the target would push the peaks past `TP`, ffmpeg silently falls back to dynamic mode. If that happens, choose a lower target for the whole soundtrack.

  On the target itself: -16 LUFS is a streaming target. What matters in a game is that all music files are consistent with each other; the engine's music bus then usually turns music down further so dialogue and sound effects have room.
- **Then cut the loop** in a DAW (Audacity or Reaper is enough): find two bars at the same position in the phrase, cut on the downbeat and crossfade a few milliseconds.
- **Split stems** with a stem separation tool (several services offer it, and open models like Demucs run locally) into drums, bass and the rest, then build simple adaptive layers from those. Apply the same gain to every stem of a track instead of normalizing them separately, or the mix falls apart when the layers play together.

The honest assessment: generated music is fine for jam games, prototypes and background ambience. A memorable main theme is still something players notice, and it is where hiring a composer pays off most.

## Sound effects

Sound effects may be the most underrated use of generative audio. A game needs hundreds of short, specific sounds, and stock libraries never have exactly the "wet footstep on a wooden plank in a cave" you want.

### The tools

- **Stable Audio Open** (Stability AI, June 2024) is an open 1.1B-parameter model aimed precisely at this: footsteps, door creaks, ambiences and field recordings, explicitly including video games and game development as a use case.[^23] It is better at effects than at music. By 2026 standards it is an old model, but sound effects are short and simple enough that it still holds up. Its license changed over time; the current Stability AI Community License allows commercial use for individuals and companies with up to $1M in annual revenue, beyond which you need an enterprise license.[^24]
- **Stable Audio Open Small** (Stability AI and Arm, May 2025) is a 341M-parameter version that generates up to 11 seconds of audio and runs on an ordinary CPU, even on a phone.[^25] That makes it handy for quickly generating batches of variations on a laptop without a GPU. Same Community License.
- **ElevenLabs Sound Effects** generates effects from a text prompt in the web UI and through the API. Version 2 of the model brought longer clips and better audio quality,[^26] and it can generate **seamless loops** of up to 30 seconds, which is exactly what you want for ambiences like wind, rain or machinery hum.[^27] On paid plans the output can be used commercially without attribution; the free plan has stricter terms (attribution, and in places personal use only), so read the sound effects terms before shipping anything made on it.[^28]

### Making them game-ready

Some tips that carry over from traditional sound design:

- **Ask for dry, mono sounds.** Generators like to output stereo files with room reverb baked in, because that sounds nice on its own. For 3D positional audio in Godot, Unreal or Unity, the engine wants **mono, dry** clips: the spatializer pans the sound based on where it comes from, and the engine's reverb zones add the room. A baked-in reverb makes a footstep in a small closet sound like it's in a cathedral. Prompt for "dry, close-mic, no reverb" and downmix positional effects to mono (`ffmpeg -i step.wav -ac 1 step_mono.wav`). This is the audio version of "no baked lighting in the albedo". Keep stereo only for non-positional sounds like UI clicks and music.
- **Generate variations.** Ten slightly different footsteps, picked at random and pitch-shifted by a few percent, sound natural. One footstep repeated sounds like a machine gun.
- **Trim and clean.** Generated effects often have a bit of silence, a tail or noise at the start. Cut them tight so they sync with the animation.
- **Layer.** A satisfying sword hit is usually a whoosh, a metallic impact and a low thump. Generate the parts separately and mix them.

## Licenses, copyright and disclosure

The technical problems are solvable. The legal ones need more care, and they differ by tool.

### Model licenses

Check the license of every model, not just the output. Concretely, for the tools above:

| Tool | Runs | License situation |
| --- | --- | --- |
| TRELLIS.2 | Local | MIT |
| Hunyuan3D 2.1 | Local | Community License, **not licensed in EU, UK, South Korea** |
| Cube 3D | Local | **Research-only** RAIL license |
| Materialize, DeepBump | Local | GPL-3.0 (the tools, not your textures) |
| ACE-Step 1.5 | Local | MIT |
| Stable Audio Open (and Small) | Local | Community License, commercial use up to $1M revenue |
| Suno v6 | Hosted | Commercial use on paid plans, download caps |
| Udio | Hosted | Walled garden, no export |
| Meshy, Tripo, Eleven Music, ElevenLabs SFX | Hosted | Depends on plan, read the terms |

A note on what "cleared for commercial use" means for hosted services: the platform is telling you that *its terms* allow you to sell things you made with it. That is not the same as a guarantee. Indie-tier plans rarely include indemnification, so if a third party claims your generated track or model infringes their work, you are the one dealing with it, not the platform.

### Copyright on the output

In the US, the Copyright Office's January 2025 report on copyrightability concluded that AI outputs are protected only where a human author has determined sufficient expressive elements. Creative arrangement or modification of the output can qualify; prompts alone do not.[^29] Using AI as a tool inside a larger human-made work does not bar protection for the work as a whole.

German law gets to the same place through a different route. Copyright here protects only *persönliche geistige Schöpfungen*, personal intellectual creations (§ 2(2) UrhG), and in February 2026 the Munich local court (Amtsgericht München) applied that to three AI-generated logos. The person who generated them had described their prompting process in detail; the court still found no protection, because the prompts did not leave the AI so little freedom that the result expressed the user's personality.[^30]

For a game, this means: your game is protected, but a model or track you generated and shipped unchanged may not be, and a competitor could reuse it. The more you edit, retopologize, repaint and arrange, the stronger your claim. That is one more reason to treat generated output as raw material, not a finished asset.

### Keep a provenance log

For every generated asset that ships, write down the tool, the model version, the prompt, the seed (if there is one), the date and what you changed afterwards. A plain text file or a spreadsheet next to the asset folder is enough. It costs a minute per asset and pays off in three situations: when a publisher's due diligence asks where your assets came from, when you fill in Steam's disclosure form, and when you need to show how much human work went into something for a copyright claim.

### Steam's disclosure rules

Steam asks developers to disclose generative AI use on the Steamworks content survey, and the disclosure shows up on the store page. In January 2026, Valve narrowed the form: AI tools used behind the scenes (coding assistants, efficiency tools) no longer need to be disclosed. What does need to be disclosed is generated content that players see or hear in the game, plus any content generated live while the game runs.[^31] Generated 3D models, textures, music and sound effects that ship in your game all fall into the first category, and your provenance log tells you exactly what to list.

### What players think

The developers themselves are split. In GDC's November 2026 State of the Game Industry report, 40% of industry professionals said they use generative AI tools at work, up from 36%, while 55% said they think generative AI is harming the industry.[^32] Players are, if anything, more skeptical, and a store page disclosure is one of the first things some of them look for. Using GenAI for background props and footsteps is unlikely to bother anyone. Using it for your key art, your main character and your main theme is the most visible use, and the most likely to draw criticism.

## Where it makes sense today

Putting it all together:

- **Prototyping and game jams**: an easy yes. Placeholder assets that look 70% right are much better than gray boxes when you are testing whether a game is fun.
- **Background props, environment clutter, tileable textures**: yes, with cleanup. This is where the time savings are real.
- **Sound effect variations and ambiences**: yes. Probably the best effort-to-value ratio of anything here.
- **Background music and ambient loops**: yes, with editing for loops and loudness.
- **Hero characters, main themes, key art**: no. Not because the tools can't produce something, but because these are the assets that define how your game looks, sounds and feels. Players notice them, and cleanup costs as much as making them properly.

The pattern is the same for every asset type: GenAI is very good at producing *a lot of decent material quickly*, and still weak at producing *one specific, consistent, intentional thing*. Games need both. Use the tools for the first, and spend the time you save on the second.

[^1]: [TRELLIS.2 project page](https://microsoft.github.io/TRELLIS.2), Microsoft; paper: [arXiv 2512.14692](https://arxiv.org/abs/2512.14692).
[^2]: [microsoft/TRELLIS.2-4B](https://huggingface.co/microsoft/TRELLIS.2-4B), model card on Hugging Face (MIT license).
[^3]: [microsoft/TRELLIS.2 README](https://github.com/microsoft/TRELLIS.2), Microsoft on GitHub (requirements section).
[^4]: [Hunyuan3D-2.1 README](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1), Tencent on GitHub.
[^5]: [Tencent Hunyuan 3D 2.1 Community License Agreement](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1/blob/main/LICENSE), Tencent on GitHub.
[^6]: [Tencent HY 3D 3.1](https://cgworld.jp/flashnews/01-202602-TencentHY3D.html), CGWORLD (Japanese); [tencent/hunyuan-3d-3.1](https://replicate.com/tencent/hunyuan-3d-3.1), Replicate.
[^7]: [Introducing Roblox Cube: Our Core Generative AI System for 3D and 4D](https://corp.roblox.com/newsroom/2025/03/introducing-roblox-cube), Roblox; [Cube 3D generation tools and APIs for creators](https://devforum.roblox.com/t/beta-cube-3d-generation-tools-and-apis-for-creators/3558947), Roblox DevForum.
[^8]: [Cube3D Research-Only RAIL-MS License](https://github.com/Roblox/cube/blob/main/LICENSE), Roblox on GitHub.
[^9]: [CubePart: Roblox's open-vocabulary, part-controllable 3D generator](https://about.roblox.com/newsroom/2026/05/cubepart-roblox-open-vocabulary-part-controllable-3d-generator), Roblox, May 2026.
[^10]: [Meshy-6 officially released](https://cgworld.jp/flashnews/01-202601-Meshy-6.html), CGWORLD (Japanese), January 2026.
[^11]: [AI Rigging](https://www.meshy.ai/features/ai-auto-rigging), Meshy.
[^12]: [Are there AI tools that automate retopology and UV cleanup?](https://www.tripo3d.ai/blog/ai-retopology-uv-cleanup), Tripo.
[^13]: [Tripo 3.1 model review](https://blog.neural4d.com/comparisons/tripo-3-1-model-review/), Neural4D.
[^14]: [Free tool Materialize converts photos to PBR materials](https://www.cgchannel.com/2018/10/free-tool-materialize-converts-photos-to-pbr-materials), CG Channel; source code at [BoundingBoxSoftware/Materialize](https://github.com/BoundingBoxSoftware/Materialize) (GPL-3.0).
[^15]: [HugoTini/DeepBump](https://github.com/HugoTini/DeepBump), GitHub (GPL-3.0); see also [These free AI add-ons create PBR materials inside Blender](https://www.cgchannel.com/2023/02/these-free-ai-add-ons-create-pbr-materials-inside-blender), CG Channel.
[^16]: [Warner Music Group strikes 'landmark' deal with Suno; settles copyright lawsuit](https://www.musicbusinessworldwide.com/warner-music-group-settles-with-suno/), Music Business Worldwide.
[^17]: [Suno launches v6 AI music models in partnership with WMG, BMG, and Believe](https://musicbusinessworldwide.com/suno-v6-ai-music-models-launch-in-partnership-with-wmg-bmg-and-believe), Music Business Worldwide; [Suno launches AI music models trained on licensed Warner and BMG catalogue](https://thenextweb.com/news/suno-v6-warner-bmg-believe-licensed-models), The Next Web.
[^18]: [An update to our downloads policy and Terms of Service](https://about.suno.com/blog/suno-updates-tos), Suno.
[^19]: [Universal Music settles Udio lawsuit, strikes deal for licensed AI music platform](https://www.musicbusinessworldwide.com/universal-music-settles-udio-lawsuit-strikes-deal-for-licensed-ai-music-platform), Music Business Worldwide; [WMG settles Udio lawsuit](https://www.musicbusinessworldwide.com/warner-music-settles-udio-lawsuit-strikes-licensing-deal-with-ai-platform), Music Business Worldwide.
[^20]: [Udio taps content-security BuyDRM to secure its AI music 'walled garden'](https://www.musicbusinessworldwide.com/udio-taps-content-security-buydrm-to-secure-its-ai-music-walled-garden/), Music Business Worldwide; [Udio's licensed AI music app will be called Starstruck](https://www.musicbusinessworldwide.com/udios-licensed-ai-music-app-will-be-called-starstruck-with-four-creation-modes-for-fans-report/), Music Business Worldwide.
[^21]: [Eleven Music, new AI rival to Suno, launches with Merlin, Kobalt licensing deals in the bag](https://musicbusinessworldwide.com/eleven-music-new-ai-rival-to-suno-launches-with-merlin-kobalt-licensing-deals-in-the-bag), Music Business Worldwide; [ElevenLabs launches its own royalty-free AI music service](https://www.engadget.com/ai/elevenlabs-launches-its-own-royalty-free-ai-music-service-183033630.html), Engadget.
[^22]: [ACE-Step/acestep-v15-base](https://huggingface.co/ACE-Step/acestep-v15-base/blob/main/README.md), model card on Hugging Face (MIT license); paper: [ACE-Step 1.5: Pushing the Boundaries of Open-Source Music Generation](https://arxiv.org/abs/2602.00744), arXiv 2602.00744.
[^23]: [Introducing Stable Audio Open](https://stability.ai/news/introducing-stable-audio-open), Stability AI, June 2024; paper: [arXiv 2407.14358](https://arxiv.org/abs/2407.14358v2).
[^24]: [stabilityai/stable-audio-open-1.0](https://huggingface.co/stabilityai/stable-audio-open-1.0), model card on Hugging Face; [Stable Audio Open: Research Paper](https://stability.ai/news/stable-audio-open-research-paper), Stability AI.
[^25]: [Stability AI and Arm release Stable Audio Open Small](https://stability.ai/news/stability-ai-and-arm-release-stable-audio-open-small-enabling-real-world-deployment-for-on-device-audio-control), Stability AI, May 2025; [Stability AI releases an audio-generating model that can run on smartphones](https://techcrunch.com/2025/05/14/stability-ai-releases-an-audio-generating-model-that-can-run-on-smartphones), TechCrunch.
[^26]: [ElevenLabs releases version 2 of its AI sound effects model with longer clips and better audio quality](https://the-decoder.com/elevenlabs-releases-version-2-of-its-ai-sound-effects-model-with-longer-clips-and-better-audio-quality/), The Decoder.
[^27]: [Sound effects](https://elevenlabs.io/docs/capabilities/sound-effects), ElevenLabs documentation.
[^28]: [Sound Effects Terms](https://elevenlabs.io/sound-effects-terms), ElevenLabs; [Loop sound effects](https://elevenlabs.io/sound-effects/loop), ElevenLabs.
[^29]: [Copyright Office Releases Part 2 of Artificial Intelligence Report](https://copyright.gov/newsnet/2025/1060.html), U.S. Copyright Office, January 2025; [Inside the Copyright Office's Report on Copyrightability](https://blogs.loc.gov/copyright/2025/02/inside-the-copyright-offices-report-copyright-and-artificial-intelligence-part-2-copyrightability/), Library of Congress.
[^30]: [AG München, Endurteil v. 13.02.2026 – 142 C 9786/25](https://www.gesetze-bayern.de/Content/Document/Y-300-Z-GRURRS-B-2026-N-1513), Bayern.Recht (German); [Once again: no copyright protection for AI-generated output](https://www.taylorwessing.com/en/insights-and-events/insights/2026/02/once-again-no-copyright-proetection-for-ai-generated-output), Taylor Wessing.
[^31]: [Steam updates AI disclosure form to specify that it's focused on AI-generated content that is consumed by players](https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/), PC Gamer; [Valve has 'significantly' rewritten Steam's rules for how developers must disclose AI use](https://www.videogameschronicle.com/news/valve-has-significantly-rewritten-steams-rules-for-how-developers-much-disclose-ai-use), VGC.
[^32]: [GDC November 2026 survey shows 40 percent of developers using generative AI](https://www.gamingonlinux.com/2026/11/gdc-november-2026-survey-shows-40-percent-of-developers-using-generative-ai/), GamingOnLinux.
