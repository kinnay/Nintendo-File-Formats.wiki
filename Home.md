## AAL
This is a first-party audio framework that uses [nw::snd / nn::atk](#nintendoware) internally.

* [BARSLIST files (audio resource lists)](BARSLIST-File-Format)
* [BARS files (audio resources)](BARS-File-Format)
* [BAMTA files (audio metadata)](BAMTA-File-Format) 
* [BAATN files (audio attenuators)](BAATN-File-Format)
* [BAROC files (roll off curves)](BAROC-File-Format)
* [BACTC files (custom curves)](BACTC-File-Format)
* [BAUDC files (unit distance curves)](BAUDC-File-Format)
* [BAACL files (attenuation culling)](BAACL-File-Format)
* [BAGST files (audio group settings)](BAGST-File-Format) 
* [BLAL files (loop asset list)](BLAL-File-Format)

## AGL
This is a first-party library that mostly deals with shaders and textures.
* [PMAA files (graphics parameters)](PMAA-File-Format)
* [SHARCFB files (binary shader archives)](SHARCFB-File-Format) 
* SHARC files (shader archives) 

## AL
This is the engine behind Super Mario 3D World and Super Mario Odyssey. It is the first library that implemented the BYAML file format. Later, the code that implements the BYAML file format was moved into the LunchPack engine.

* [BYAML files (binary yaml)](BYAML-File-Format) 

## ELINK / SLINK
First-party libraries that controls particle and sound effects respectively. Later, these libraries were merged into a single library (XLINK).

* [ELINK files (effect links)](ELINK-File-Format) 

## GFD
This is a tiny library that loads textures and shaders from gtx/gsh files.
* [Gfx2 files (GX2 shaders and textures)](Gfx2-File-Format) 

## LMS
LibMessageStudio is a tiny library that loads message files.
* [Overview](LMS-File-Format) 
* [MSBT files (messages)](MSBT-File-Format) 
* [MSBP files (projects)](MSBP-File-Format) 
* [MSBF files (flow charts)](MSBF-File-Format) 

## LP
LunchPack is an engine that is used in many modern first-party games, such as Super Mario Maker, Splatoon, and even Nintendo Labo. It was first seen in Nintendo Land, whose code name is 'Lunch'. This is probably where the library got its name.

* [BYAML files (binary yaml)](BYAML-File-Format) 

## NW
NintendoWare is a middleware library for audio, ui, and model rendering.

`nw::eft` / `nn::vfx`:
* [PTCL files (particle effects)](PTCL-File-Format)

`nw::g3d` / `nn::g3d`:
* [BFRES files (model archives)](http://mk8.tockdom.com/wiki/BFRES_(File_Format)) 

`nw::lyt` / `nn::ui2d`:
* [BFFNT files (fonts)](BFFNT-File-Format) 
* BFLYT files (layouts) 
* [BFLIM files (layout images)](BFLIM-File-Format) 
* BFLAN files (layout animations) 

`nw::snd` / `nn::atk`:
* [Overview](Sound-File-Overview) 
* [BFSAR files (sound archives)](BFSAR-File-Format) 
* [BFGRP files (sound groups)](BFGRP-File-Format) 
* [BFBNK files (instrument banks)](BFBNK-File-Format) 
* [BFWAR files (wave archives)](BFWAR-File-Format) 
* [BFWAV files (wave files)](BFWAV-File-Format) 
* [BFWSD files (wave sounds)](BFWSD-File-Format) 
* [BFSEQ files (sequence sounds)](BFSEQ-File-Format) 
* [BFSTM files (stream sounds)](BFSTM-File-Format)
* [BFSTP files (stream sound prefetch)](BFSTP-File-Format)

`nn::bezel`:
* [BEA files (bezel archives)](BEA-File-Format)

## SEAD
This is Nintendo's private standard library. This library is used by many first-party games like Mario and Splatoon, and most other first-party libraries (like [AAL](#aal)) use this library internally as well.

* [SARC files (archives)](SARC-File-Format)
* [SZS files (yaz0 compression)](SZS-File-Format)

## XLINK2
A first-party library that controls particle and sound effects. It uses [AAL](#aal) and [nw::eft / nn::vfx](#nintendoware) internally.

* [BSLNK / BELNK files (sound/effect links)](XLINK-File-Format) 

## Donkey Kong Country: Tropical Freeze (Wii U)
* [PAK files (archives)](PAK-File-Format)
* [ROOM files (game areas)](ROOM-File-Format) 
* [CMDL files (models)](DKCTF-Model-Files) 
* [SMDL files (skinned models)](DKCTF-Model-Files)
* [WMDL files (world models)](DKCTF-Model-Files)
* [CHAR files (characters)](CHAR-File-Format) 
* [TXTR files (textures)](TXTR-File-Format) 
* [MTRL files (materials)](MTRL-File-Format) 
* [LDTA files (loose data)](LDTA-File-Format) 
* [Super guide / replay files](DKCTF-Replay-Files) 

## Mario Kart 8 (Wii U)
* [Replay files](MK8-Replay-Files)

## New Super Mario Bros. U
* [Level files](NSMBU-Levels)
* [Tileset files](NSMBU-Tilesets) 
* [Save data (rp_savedata.dat)](NSMBU-Save-Data) 

## Super Mario Maker 2
* [Level files](SMM-2-Level-Files) 
* [Ninji ghost files](SMM-2-Ninji-Ghosts) 

## SNES - Nintendo Switch Online
* [ROM files](SFROM-File-Format) 
* [Break files](Break-File-Format) 

## Tomorrow Corporation
This company has developed Switch games such as Human Resource Machine and 7 Billion Humans.
* [PAK files (archives)](PAK-File-Format-(Tomorrow-Corporation)) 