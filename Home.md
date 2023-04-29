> :green_circle: = documentation is complete.<br>
> :yellow_circle: = structure is documented, but some fields are unknown, or the explanation could be improved.<br>
> :orange_circle: = structure is mostly documented, but some sections are missing or unknown.<br>
> :red_circle: = no documentation yet.

## AAL
This is a first-party audio framework that uses [nw::snd / nn::atk](#nintendoware) internally.

* [BARSLIST files (audio resource lists)](BARSLIST-File-Format) :green_circle:
* [BARS files (audio resources)](BARS-File-Format) :green_circle:
* [AMTA files (audio metadata)](AMTA-File-Format) :yellow_circle: 
* [BAATN files (audio attenuators)](BAATN-File-Format) :yellow_circle:
* [BAUDC files (unit distance curves)](BAUDC-File-Format) :yellow_circle:
* [BAGST files (audio group settings)](BAGST-File-Format) :yellow_circle: 
* [BLAL files (loop asset list)](BLAL-File-Format) :green_circle:

## AGL
This is a first-party library that mostly deals with shaders and textures.
* [PMAA files (graphics parameters)](PMAA-File-Format) :yellow_circle:
* [SHARCFB files (binary shader archives)](SHARCFB-File-Format) :green_circle: 
* SHARC files (shader archives) :red_circle: 

## AL
This is the engine behind Super Mario 3D World and Super Mario Odyssey. It is the first library that implemented the BYAML file format. Later, the code that implements the BYAML file format was moved into the LunchPack engine.

* [BYAML files (binary yaml)](BYAML-File-Format) :yellow_circle: 

## ELINK / SLINK
First-party libraries that controls particle and sound effects respectively. Later, these libraries were merged into a single library (XLINK).

* [ELINK files (effect links)](ELINK-File-Format) :yellow_circle: 

## GFD
This is a tiny library that loads textures and shaders from gtx/gsh files.
* [Gfx2 files (GX2 shaders and textures)](Gfx2-File-Format) :green_circle: 

## LMS
LibMessageStudio is a tiny library that loads message files.
* [Overview](LMS-File-Format) :yellow_circle: 
* [MSBT files (messages)](MSBT-File-Format) :green_circle: 
* [MSBP files (projects)](MSBP-File-Format) :green_circle: 
* [MSBF files (flow charts)](MSBF-File-Format) :orange_circle: 

## LP
LunchPack is an engine that is used in many modern first-party games, such as Super Mario Maker, Splatoon, and even Nintendo Labo. It was first seen in Nintendo Land, whose code name is 'Lunch'. This is probably where the library got its name.

* [BYAML files (binary yaml)](BYAML-File-Format) :yellow_circle: 

## NintendoWare
This is a middleware library for audio, ui, and model rendering.

`nw::eft` / `nn::vfx`:
* [PTCL files (particle effects)](PTCL-File-Format) :orange_circle:

`nw::g3d` / `nn::g3d`:
* [BFRES files (model archives)](http://mk8.tockdom.com/wiki/BFRES_(File_Format)) :green_circle: 

`nw::lyt` / `nn::ui2d`:
* [BFFNT files (fonts)](BFFNT-File-Format) :yellow_circle: 
* BFLYT files (layouts) :red_circle: 
* [BFLIM files (layout images)](BFLIM-File-Format) :green_circle: 
* BFLAN files (layout animations) :red_circle: 

`nw::snd` / `nn::atk`:
* [Overview](Sound-File-Overview) :green_circle: 
* [BFSAR files (sound archives)](BFSAR-File-Format) :yellow_circle: 
* [BFGRP files (sound groups)](BFGRP-File-Format) :yellow_circle: 
* [BFBNK files (instrument banks)](BFBNK-File-Format) :yellow_circle: 
* [BFWAR files (wave archives)](BFWAR-File-Format) :green_circle: 
* [BFWAV files (wave files)](BFWAV-File-Format) :green_circle: 
* [BFWSD files (wave sounds)](BFWSD-File-Format) :orange_circle: 
* [BFSEQ files (sequence sounds)](BFSEQ-File-Format) :green_circle: 
* [BFSTM files (stream sounds)](BFSTM-File-Format) :orange_circle: 

`nn::bezel`:
* [BEA files (bezel archives)](BEA-File-Format) :orange_circle:

## SEAD
This is Nintendo's private standard library. This library is used by many first-party games like Mario and Splatoon, and most other first-party libraries (like [AAL](#aal)) use this library internally as well.

* [SARC files (archives)](SARC-File-Format) :green_circle:
* [SZS files (yaz0 compression)](SZS-File-Format) :green_circle:

## XLINK2
A first-party library that controls particle and sound effects. It uses [AAL](#aal) and [nw::eft / nn::vfx](#nintendoware) internally.

* [BSLNK / BELNK files (sound/effect links)](XLINK-File-Format) :yellow_circle: 

## Donkey Kong Country: Tropical Freeze (Wii U)
* [PAK files (archives)](PAK-File-Format) :green_circle:
* [ROOM files (game areas)](ROOM-File-Format) :orange_circle: 
* [CMDL files (models)](DKCTF-Model-Files) :orange_circle: 
* [SMDL files (skinned models)](DKCTF-Model-Files) :orange_circle:
* [WMDL files (world models)](DKCTF-Model-Files) :orange_circle:
* [CHAR files (characters)](CHAR-File-Format) :yellow_circle: 
* [TXTR files (textures)](TXTR-File-Format) :yellow_circle: 
* [MTRL files (materials)](MTRL-File-Format) :yellow_circle: 
* [LDTA files (loose data)](LDTA-File-Format) :yellow_circle: 
* [Super guide / replay files](DKCTF-Replay-Files) :yellow_circle: 

## Mario Kart 8 (Wii U)
* [Replay files](MK8-Replay-Files) :orange_circle:

## New Super Mario Bros. U
* [Level files](NSMBU-Levels) :orange_circle:
* [Tileset files](NSMBU-Tilesets) :yellow_circle: 
* [Save data (rp_savedata.dat)](NSMBU-Save-Data) :yellow_circle: 

## Super Mario Maker 2
* [Level files](SMM-2-Level-Files) :orange_circle: 
* [Ninji ghost files](SMM-2-Ninji-Ghosts) :yellow_circle: 

## SNES - Nintendo Switch Online
* [ROM files](SFROM-File-Format) :orange_circle: 
* [Break files](Break-File-Format) :orange_circle: 

## Tomorrow Corporation
This company has developed Switch games such as Human Resource Machine and 7 Billion Humans.
* [PAK files (archives)](PAK-File-Format-(Tomorrow-Corporation)) :yellow_circle: 