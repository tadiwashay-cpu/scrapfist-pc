# Credits

## Made for this game
- **Fighter rig and its 92 base animations**: authored for Scrapfist in
  Blender with `tools/blender/` scripts. 38 of them are replaced in the game by
  the retargeted clips listed under third-party assets.
- **Fighters, weapons, arena**: built from boxes in code (`src/`).
- **Weapon models and organic props** (palms, rocks, bushes, driftwood, grass,
  starfish): modelled in code in Blender by `tools/blender/build_weapons.py`
  and `tools/blender/build_props.py`.
- **Sound effects**: synthesised at startup by `src/autoload/audio.gd`.
- **Weapon sounds** (`assets/audio/sfx`: nail, blast, thoonk, flame, fire, hiss,
  saw, hum): original, synthesised by `tools/fx/build_shots.py`.
- **Effect textures** (`assets/fx/`: smoke, fire, flashes, cracks): drawn in
  code by `tools/fx/build_fx.py`; colour table by `tools/fx/build_grade.py`.
- **Map kit** (`assets/props/kit.glb`: containers, wagons, machines, crates,
  boats, huts, lamps...): modelled in code by `tools/kit/build_kit.py`, shade
  baked in; its boards, sheets and cloth use the photo surfaces listed below.
- **Ground marks** (`assets/textures/decals.png`), **water pattern**
  (`water_fx.png`) and **far hills and towns**: drawn in code by
  `tools/textures/` and `src/arenas/backdrop.gd`.
- **Pictures of far trees** (`assets/props/tex/tree_cards.png`): our own trees,
  photographed by `tools/capture/tree_cards.tscn`.
- **Icon and splash**: rendered from a fighter by `tools/capture/icon_render.tscn`.

## Engine and tools
  `addons/gut/` (tests only, not shipped in the APK).
- **Blender** 5.3 (GPL) is used as a tool to build the animations; no Blender
  code ships with the game.

## Third-party assets
Add every downloaded or generated asset here with its source and licence.
- **Archivo** (variable) by Omnibus-Type, SIL Open Font License 1.1
  (`assets/ui/fonts/OFL-Archivo.txt`): the interface.
- **Doto** (Black) by Oliver Lalan, SIL Open Font License 1.1
  (`assets/ui/fonts/OFL-Doto.txt`): clock, coins and speed readouts.
- **Barlow Condensed** (Medium) by Jeremy Tribby, SIL Open Font License 1.1
  (`assets/ui/fonts/OFL.txt`): the Scrap Yard's painted sign.
- **Clothing textures** (`assets/fighters/cloth.png`, `cloth_n.webp`): cut
  down and evened out by `tools/polyhaven/cloth.py` from [Poly Haven](https://polyhaven.com),
  CC0: Cotton Jersey, Jogging Melange, Denim Fabric 04, Brown Leather, Crepe
  Satin, Caban, Ribbed Corduroy, Waffle Pique Cotton, Rough Linen. The skin,
  hair, plaid, mesh holes and wrinkles are drawn by the script; faces, folds,
  camouflage, tattoos and prints are our own (`tools/blender/char_*.py`). The characters
  and their clothes are original models (no real brands or logos).
- **vvs logo** (`assets/fighters/vvs.png`): the owner's own, supplied by them.
- **Weapon surface** (`assets/weapons/detail.png`): packed by
  `tools/polyhaven/weapon_detail.py` from [Poly Haven](https://polyhaven.com)
  metal_plate_02, dark_wood and brown_leather, CC0.
- **Surface textures and skies** from [Poly Haven](https://polyhaven.com), CC0
  (public domain), fetched by `tools/polyhaven/fetch.py`. Colour and normal
  maps at 1024 px in `assets/textures/`: sand = Dense Sand (Dimitrios Savva);
  rock = Rock Face 03 (Dario Barresi, Rico Cilliers); wood = Weathered Planks
  (Dario Barresi, Dimitrios Savva); metal = Metal Plate 02 (Rob Tuytel); rust
  = Rusty Painted Metal (Amal Kumar); concrete = Concrete Floor Worn 02
  (Dimitrios Savva); forest = Forest Ground 03 (Rob Tuytel); grass = Leafy
  Grass (Charlotte Baglioni); dirt = Stony Dirt Path (eye-candy.xyz); cliff =
  Rock Boulder Dry (Dimitrios Savva, Rico Cilliers); container = Box Profile
  Metal Sheet (Amal Kumar); asphalt = Worn Asphalt (Amal Kumar); bark = Pine
  Bark (Dimitrios Savva); bark_palm = Palm Tree Bark (Dimitrios Savva, Rico
  Cilliers); wetsand = Damp Beach Sand (Dimitrios Savva); corrugated = Worn
  Corrugated Iron (Jenelle van Heerden, Dimitrios Savva). Skies (upper half,
  4096x1024) in `assets/sky/`: beach_island = Kloofendal 48d Partly Cloudy
  (Pure Sky) (Greg Zaal, Jarod Guest); harbor_factory = Industrial Sunset
  (Pure Sky) (Jarod Guest, Sergej Majboroda); timber_hollow = Qwantani Late
  Afternoon (Pure Sky) (Greg Zaal, Jarod Guest); blockout_yard = Wasteland
  Clouds (Pure Sky) (Jarod Guest, Sergej Majboroda).
- **Realistic props** (`assets/props/props_real.glb`, `assets/props/tex/`,
  0.10): made from [Poly Haven](https://polyhaven.com) assets, all CC0, by
  `tools/blender/build_real_props.py` (decimated, colour and relief baked) and
  `tools/blender/prop_textures.py` (leaves composed into branches):
  - rocks: Namaqualand Boulder 03, 04, 05, 06; stump: Tree Stump 01;
    driftwood: Dead Quiver Trunk, Dead Quiver Branch 01
  - clutter: Old Tyre, Barrel 01, Barrel 02, Concrete Road Barrier 02, Metal
    Jerrycan Green, Stone Fire Pit; crate and pallet: modelled for this game
    with Weathered Planks
  - trees: twigs of Fir Tree 01, leaves of Island Tree 02, blades of Grass
    Medium 02 (palm fronds); bark: Pine Bark, Palm Tree Bark
  - small plants: Fern 02, Grass Medium 01, Grass Medium 02, Dandelion 01,
    Celandine 01, Flower Empodium, Flower Gazania
- **Cars** (`assets/vehicles/*.glb`, one file a car):
  - Dart, Runner, Carbon, Brawler, Hauler, Crusher, Rammer, Scrapper and Tank:
    made from "Cars for Arcade Demolition Racing Games" by InvoGames, Unity
    Asset Store (bought by the owner; Asset Store EULA: allowed inside the game,
    private repository only, never the source models on their own). Decimated,
    interiors removed, baked to vertex colours and given ram bars by
    `tools/blender/build_racers.py`.
  - Southpaw, Sidestep, Jab, Feint, Haymaker, Uppercut, Knuckle, Headbutt,
    Clinch and Heavy Bag: original, modelled in code for this game
    (`tools/blender/build_own_cars.py`, `car_kit.py`), wheels too.
- **Sound effects and ambience** (`assets/audio/`): generated for this game
  with [Mirelo](https://mirelo.ai) text-to-SFX on the owner's account (41
  prompts, 58 takes), trimmed, normalised and converted to OGG.
- **Music** (`assets/audio/music/`): ten original tracks made for this game
  with ACE-Step 1.5 XL Turbo (weights `ACE-Music/acestep-v15-xl-turbo-diffusers`,
  MIT licence; its authors allow commercial use of the output). The lyrics were
  written for this game; no artist, song or voice was named or imitated.
  Prompts, lyrics and seeds: `tools/audio/`.
- **Song "Static Halo"** (`assets/audio/music/static_halo.ogg`) and the new blows, swings and
  steps in `assets/audio/sfx/` (list: `tools/audio/eleven/jobs.py`): made with ElevenLabs on the
  owner's free plan; our own words. Read ElevenLabs' current terms before any commercial use.
- **Logo** (`assets/ui/logo*.png`, icons, start picture): the owner's own picture, cut out by
  `tools/ui/build_logo.py`.
- **Announcer** (`assets/audio/voice/`): made with ElevenLabs (elevenlabs.io),
  model Eleven v4, library voice "David - Sports Arena Announcer". Made on the
  owner's free plan: read ElevenLabs' current terms before any commercial use.
- **Fighter voices** (`assets/audio/sfx/v_*.ogg`): invented voices, designed
  from a written description with Qwen3-TTS-12Hz-1.7B-VoiceDesign and -Base
  (Apache 2.0). No real person's voice was used.
- **Newer effects** (footsteps, blows, clashes, water, cars, crowd, loops, the
  Scrap Yard's bed): calculated by `tools/audio/synth_sounds.py`, made for this
  game.
- **Rain loop** (`assets/audio/loops/rain_loop.ogg`): calculated by
  `tools/audio/build_rain.py`, made for this game.
- Used only to check and choose takes, nothing of them ships: Demucs (MIT),
  Whisper large-v3-turbo (MIT).
- **Enamel, canvas and thatch** (`assets/textures/enamel.jpg`, `canvas.jpg`,
  `thatch.jpg` and their `_n` maps): Green Metal Rust, Hessian 230 and Thatch
  Roof Angled from [Poly Haven](https://polyhaven.com), CC0.
- **Map and mode pictures** (`assets/ui/loading/`, `assets/ui/modes/`):
  screenshots of this game (`tools/capture/arena_cards.gd`,
  `track_cards.gd`).
- **Track signs and adverts** (`assets/tracks/signs.jpg`): invented names, drawn
  in code for this game (`tools/tracks/gen_signs.py`).
- **Icons and button art** (`assets/ui/icons.svg`): drawn in code for this game
  (`tools/ui/build_icons.py`, `tools/ui/button_art.py`).
- **Wrecked cars** (`assets/props/cars.glb`, `cars_color.jpg`,
  `cars_detail.jpg`): made from the car models of "Cars for Arcade Demolition
  Racing Games" by InvoGames (Unity Asset Store EULA), crushed, decimated and re-textured by
  `tools/blender/build_wrecks.py`. The licence allows them inside the game,
  not as files to share: keep them in a private repository only.
- **Toon characters, clothes, forest props and animals**: modelled in code
  for this game in Blender (`tools/blender/build_characters.py`,
  `tools/blender/build_props.py`).
- **Fighter animations** in `assets/fighters/mocap.res`, retargeted to our rig
  and retimed by `tools/anim/retarget.gd` (table: `tools/anim/moves_table.gd`):
  - *Universal Animation Library* by [Quaternius](https://quaternius.com), CC0:
    Sword_Idle, Walk, Walk_Sword, Run, Run_Sword, Sprint, Sprint_Sword,
    Backpedal_Sword, Strafe_L_Sword, Strafe_R_Sword (upper body), Slash_A,
    Slash_B, Slash_C, Block, Jump_Start, Jump_Rise, Fall (and their _Sword
    versions), Land_Sword, Land_Hard_Sword, Dodge_Roll; and the motion of
    Backpedal, Land, Land_Hard and Throw.
  - *Rifle and grenade moves* (16 clips) from Adobe Mixamo: free to use inside
    a game, never passed on as files.
  - *Brawler Animations Sample* (Unity Asset Store EULA: use inside the game
    only, the clips may not be redistributed, so the repository must be
    private): Idle, Jab, Kick, Block_Fists, Hit_Front, Hit_Back, Stagger; the
    upper body of Strafe_L and Strafe_R; the guard pose that Backpedal, Land,
    Land_Hard, Throw, Cross and GetUp_Back settle into.
  - *Martial Art Animations Sample* (Unity Asset Store EULA, same terms):
    Cross, GetUp_Back.
