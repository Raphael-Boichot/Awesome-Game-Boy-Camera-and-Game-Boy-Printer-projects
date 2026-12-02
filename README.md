# The unofficial rabbit hole of Game Boy Camera and Game Boy Printer hacks

## Offensive disclaimer

The rules to enter the list are quite simple:

**Are listed:** 
- Projects with a proof that they did something and / or with a very minimal level of explanation.
- Non open source commercial devices because they can be dismantled to look inside.
- Compiled codes without the sources **ONLY** if they have historical / preservation value.
- A.I. generated projects if they don't fall under the next rules (i.e. they are not complete crap).

**Are not listed:** 
- Non primary sources (citations of citations, A.I. generated slop, etc.). I want the source !
- Undocumented enough / unintelligible projects. I'm quite good at guessing what people try to do but I have my limits.
- Projects / items that cannot be reproduced / bought. Like "look pals I did that" then diseappears from the internet without elaborating.
- Any information that requires being a logged member / app owner to see it. **If it's not public, it does not exist.**
- Any social media post by extension, with very few exceptions. They are just not the good support for long lasting information.
- The shitload of camera filters / apps for webcam to fake the Game Boy Camera rendering, not that it isn't interesting, it's just not the point here.

Some projets are probably yet listed in the [awesome-gbdev project](https://github.com/gbdev/awesome-gbdev) or some other cryptic listing not updated for eons but I don't care. I'm not affiliated with any online retro community. I'm maintaining this list updated for my own nerdy satisfaction only. Consider that I'm definitely bored with this niche topic when updates cease. Oh, and just to precise, I'm neither an A.I. neither native English speaker so this repository is probably full of typos.

Are you in a hurry to be addicted ? [Jump directly here !](https://github.com/Raphael-Boichot/Awesome-Game-Boy-Camera-and-Game-Boy-Printer-projects/blob/main/README.md#your-new-addiction---getting-started)

![](/Hall_of_fame.jpg)
Examples of what you can tinker entering the rabbit hole (Image credit: Raphaël BOICHOT)

# Game Boy Camera
## Flashable Cameras
- [Flashable Game Boy Camera](https://github.com/2BitWizard/GB_Mini_Camera) by 2BitWizard (mini size board) and a [comprehensive fork](https://github.com/Raphael-Boichot/GB_Mini_Camera) by Raphael-Boichot. This project is license free and compatible with the [Camera +](https://ko-fi.com/s/9457d1cc6e) and [Camera + Mini](https://ko-fi.com/s/a4d7bd649a) shells. Current version is 2.0 in the main project (option for dual ROM bank), 1.4 in the fork (single ROM bank).
- The [first project of flashable camera](https://github.com/HDR/Gameboy-Camera-Flashcart) Regular size board, dual ROM bank.
- [Game Boy Mini Camera](https://github.com/gameboycamera/game-boy-mini-camera) by gameboycamera (mini size board) and custom [stickers](https://github.com/supertazon/Game-Boy-Mini-Camera-Famicom-styled-label).
- [PicNRec AIO](https://shop.insidegadgets.com/product/gameboy-camera-picnrec-aio/), a combined all-in-one (AIO) PicNrec + flashable camera and the plain [Gameboy Camera Flash Cart](https://shop.insidegadgets.com/product/gameboy-camera-flash-cart/) (basically the AIO less the [PicNRec](https://shop.insidegadgets.com/product/gameboy-camera-picnrec/)), by InsideGadget (regular size board).
- [A MAC-GBD replica of the Game Boy Camera](https://github.com/krovma/pocket-free-cam/tree/master) by krovma. In its current state, hard to build without doing educated guesses.
- [BerryMG](https://github.com/kurogedelic/BerryMG) by kurogedelic, a RP2354 cartridge for the Game Boy and Game Boy Color with planned sensor support, stay tuned.

## FRAM mod
- [FRAM camera mod](https://gbdev.gg8.se/forums/viewtopic.php?id=843) by famiac. Honestly, never saw any working unit but why not. I anyway advise increasing the 22 pF caps to at least 33 pF.

## Custom camera ROMs
- [Photo!](https://github.com/untoxa/gb-photo) by untoxa, most curated homebrew project which basically allows extended use of the camera sensor and Game Boy Printer / Game Boy Printer emulators. Also compatible with the [Megaduck](https://fr.wikipedia.org/wiki/Mega_Duck) (also known as Cougar Boy) via a [Game Boy Camera / Megaduck adapter](https://github.com/bbbbbr/gb_to_megaduck_cart_adapter) and a special [extension card for Game Boy Camera](https://github.com/Raphael-Boichot/Megaduck-to-game-boy-camera-adapter). Photo! is also [Game Gear](https://fr.wikipedia.org/wiki/Game_Gear) compatible via an [adpater board](https://github.com/untoxa/gamegear-gbcamera-adapter).
- [2bit PXLR Studio](https://github.com/HerrZatacke/2bit-pxlr-studio) by HerrZatacke, prototype of Photo! which offers a smooth experience due to basic but efficient menus. It allows sending images by the [Game Boy speaker](https://github.com/Raphael-Boichot/custom-camera-rom-beep-tone-converter) (because, why not).

## ROM disassembly
- [Game Boy Camera disassembly](https://github.com/Raphael-Boichot/Game-Boy-Camera-disassembly) by Raphael-Boichot, work in progress.

## ROM/save hacks
- The [Game Boy Camera save format](https://github.com/Raphael-Boichot/Inject-pictures-in-your-Game-Boy-Camera-saves) explained, by Raphael-Boichot. Cheat at minigames, unlock hidden features, calibrate your camera, and more !
- [GB camera frame replacer](https://github.com/cristofercruz/gb-camera-frames) by cristofercruz, Python script to replace the built-in frames in the Game Boy Camera rom with your own.
- [Game Boy Camera Manager](https://github.com/marcrobledo/game-boy-camera-manager) by marcrobledo, A swiss knife for Game Boy Camera data managing (both savegame SRAM and ROM).

## Analogue Pocket Frenzy
- [PocketRoll](https://github.com/Guillain-RDCDE/PocketRoll) by Guillain-RDCDE, Verilog mod for infinite camera roll for the Analogue Pocket !
- [Game Boy Printer for Analogue Pocket](https://github.com/BananaWiFi/openFPGA-Game-Boy-Printer) by BananaWiFi, a Game Boy Printer core for Analogue Pocket openFPGA.

## Camera/sensor hacks
- The [DashBoy Camera](https://github.com/Raphael-Boichot/Mitsubishi-M64282FP-dashcam) by Raphael-Boichot, a DIY digital camera using the Mitsubishi M64282FP image sensor and a Raspberry Pi Pico. An ESP32 prototype is proposed [here](https://github.com/Raphael-Boichot/Play-with-the-Game-Boy-Camera-Mitsubishi-M64282FP-sensor/tree/main/ESP32_version_beta) (beware, it's a piece of crap compared to the RP2040 version).
- The [CMOS Holga](https://github.com/mupfdev/CMOS-Holga) by mupfdev. A DIY digital camera using the Mitsubishi M64282FP image sensor and a STM32. Apparently unrelated to this [old STM32 library](https://github.com/gdelazzari/STM32-GameBoy-Camera) by gdelazzari.
- The [PicNRec](https://shop.insidegadgets.com/product/gameboy-camera-picnrec/) by InsideGadget, middleman device recording images to an SD card.
- [GBCamcorder](https://github.com/furrtek/GBCameraProjects/tree/master/GBCamcorder) and [GBLiveCam](https://github.com/furrtek/GBCameraProjects/tree/master/GBLiveCam) by Furrtek, Lo-Fi portable video recorder and USB webcam using a GameBoy Camera cartridge. More on the GBCamcorder [here](http://furrtek.free.fr/?a=gbcc).
- [Use the Game Boy Camera as a Webcam](https://github.com/untoxa/pico-gb-webcamera) from Photo! with the Pico GameBoy printer, by untoxa.
- The [Gameboy Camera webcam](https://github.com/pimlu/gbcam) by pimlu, USB webcam using the Gameboy Camera.
- The [Game Boy Camera Sniffer](https://github.com/Raphael-Boichot/Game-Boy-camera-sniffer) by Raphael-Boichot, middleman analog recoder between the Game Boy Camera and its sensor. Sends real images from the sensor (before the MAC-GBD) to SD an card.
- [ArTICam](https://www.cemetech.net/projects/item.php?id=54) by Christopher Mitchell, sends Game Boy Camera sensor images to a TI-84 Plus Calculator.
- The [GameBoyGuider](https://www.deep-sky-lab.com/GameBoyGuider/gbgd.htm#Downloads) by Daniel Weitendorf, a simple and inexpensive standalone autoguider based on the M64282FP sensor.
- [The first documented attempt to hack the sensor out of scientific community](https://web.archive.org/web/20060630011231/http://geocities.com/vjkemp/gbcam.htm) by Victor Kemp, 2001. First ever color image captured with RGB filters !
- [A project from 2001](https://archive.seattlerobotics.org/encoder/200205/gbcam.html) by Dafydd Walters, implementing Vision Using a Game Boy Camera on the MRM.
- [A project of autonomous driving robot from 2001 also](https://k-y-yoshino.sakura.ne.jp/w6/w6_top.html) by K.Y. Yoshino. Looks like a personal hobby project to what I understand despite the project being very advanced.
- [A project from 2005](http://sophiateam.undrgnd.free.fr/microcontroller/camera/) by lstmarcel, Game Boy camera / PC - Serial interface.
- [A project from 2012](http://www.pidream.net/2012/08/120805.html), interfacing a M64282FP with an Arduino. An updated version of the code is proposed [here](https://github.com/Raphael-Boichot/Play-with-the-Game-Boy-Camera-Mitsubishi-M64282FP-sensor/tree/main/Arduino_Japanese_code_2012).
- A [2012 student project of autonomous driving robot](https://people.ece.cornell.edu/land/courses/ece4760/FinalProjects/s2011/bcc44_acl84_my259/bcc44_acl84_my259/index.html) by Cornell University students, using the Game Boy Camera sensor. Video [here](https://www.youtube.com/watch?v=s4di_hl58ug).
- [Another project from 2012](https://blog.kemushicomputer.com/2012/12/lsi.html) by 毛虫計算機, astrophotography with a M64282FP sensor by downclocking it.
- [A parallel interface](http://zebu.www5.50megs.com/camera.htm) for the camera sensor, unspecified date or author, may be around 2011.
- Hacking the [M64282FP](https://github.com/Raphael-Boichot/Play-with-the-Game-Boy-Camera-Mitsubishi-M64282FP-sensor) and [M64283FP](https://github.com/Raphael-Boichot/Play-with-the-Mitsubishi-M64283FP-sensor) sensors with an Arduino Uno, by Raphael-Boichot.
- A [custom sensor PCB](https://github.com/HerrZatacke/M64283FP-Camera-PCB) by HerrZatacke to decrease light leaks and adapt the M642882FP/M64283FP sensors.
- A [custom sensor PCB](https://facelesstech.wordpress.com/2023/07/03/gameboy-camera-led-flash/) by Facelesstech to add a flash to the Camera, reverse-engineered from this [another one](https://github.com/HDR/Game-Boy-Camera-Flash-Sensor-Module).
- [Reverse ingineering](https://github.com/AntonioND/gbcam-rev-engineer) of the Game Boy Camera sensor by Antonio Niño Díaz in order to integrate functions into emulators.
- [Code for an AVR microcontroller](https://github.com/shimniok/avr-gameboy-cam) by shimniok, to interface with a Game Boy Camera, pull images and send over serial to a Java applet, as well as its [probable source](https://github.com/BackupGGCode/avr-gameboy-cam).
- The [Game Boy Camera dithering patterns](https://github.com/HerrZatacke/dither-pattern-gen) explained, by HerrZatacke, and a [color extension](https://github.com/MaddoScientisto/color-dither-gbfier), by MaddoScientisto.
- [High resolution images](https://github.com/Raphael-Boichot/Game-Boy-chips-decapping-project) of the MAC-GBD mapper, by Raphael-Boichot.
- [gbc-webcam](https://github.com/wordandahalf/gbc-webcam) by wordandahalf, A color webcam made using the M64282FP silicon retina found in the Gameboy Camera (stuck in developement).

## Extract pictures from / manipulate SRAM backup
- The [Joey Junior](https://bennvenn.myshopify.com/pages/the-joey-junior-gb-gbc-gba-cart-dumper-and-flasher) by Benn Venn, with direct conversion of save to images.
- The [GBxCart](https://www.gbxcart.com/) with [FlashGBX](https://github.com/lesserkuma/FlashGBX) by lesserkuma, with direct conversion of save to images.
- [Game Boy Camera Fast Wifi Adapter](https://github.com/MattGrayYes/Game-Boy-Camera-Fast-Wifi-Adapter) by MattGrayYes, based on the [GBxCart](https://www.gbxcart.com/).
- [HDR image processing](https://github.com/seb-tourneux/gbcam-hdr-utils) by Sébastien Tourneux, take a save made in AEB mode (Auto Exposure Bracketing) with Photo! and turn it into an High Definition Range 8-bits image.
- [gbcamextract](https://github.com/jkbenaim/gbcamextract) by jkbenaim, extracts photos from Game Boy Camera saves.
- [gbcamera](https://github.com/mrdanielps/gbcamera) by mrdanielps, a Python Game Boy Camera dumper.
- [Obscura](https://github.com/svendahlstrand/obscura) by svendahlstrand, salvage your beautiful photographs from a Game Boy Camera save file.
- [gbcamtool](https://github.com/Lana-chan/gbcamtool) by Lana-chan, a web-based tool for extracting pictures out of Game Boy Camera save files.
- [Gameboy.photography](https://github.com/edd/gameboy.photography) by edd, a site that can extract Game Boy camera photos from a save file.
- [gbcamconv](https://github.com/grosshei/gbcamconv) by grosshei, convert a Game Boy Camera save file to png images.
- [gameboy-camera-image-extractor](https://github.com/thies4321/gameboy-camera-image-extractor) by thies4321, a PHP library for extracting Game Boy Camera photos from a save ram (.sav) file and writing them in the PNG format.
- [GB Cam Lab](https://github.com/RomanObaraz/gb-cam-lab) by RomanObaraz, a simple tool for exporting and editing photos from Gameboy Camera save files. Just drop your saves and enjoy your pictures !
- [Game Boy Camera save RAM photo to PNG](https://github.com/raphnet/gbcam2png) by raphnet, a command-line tool for extracting Game Boy Camera photos from a save ram (.sav) file and writing them in the PNG format.
- [Game Boy Camera format converter](https://github.com/mjcw88/game-boy-camera-format-converter) by thriftymeerkat, a simple image format converter for the Game Boy Camera and BennVenn Joey Jr.
- [DMG DarkRoom](https://github.com/clickysteve/dmg-darkroom) by clickysteve, [online utility](https://dmgdarkroom.allmyfriendsarejpegs.com/) to extract Game Boy camera saves and process them in interesting ways.
- [GB Storage](https://github.com/MaddoScientisto/GB-Storage) by MaddoScientisto, a Game Boy camera storage system API and frontend built with ASP.NET Core.
- [gbacam](https://github.com/Alexsandr0x/gbacam) by Alexsandr0x, a basic Python project to experiment with real-time access to the memory of the Nintendo Game Boy Camera cartridge.
- [GBxCAM Viewer](https://github.com/tolik518/GBxCAM-Viewer) by tolik518, an Android app to dump photos directly from your Game Boy Camera with a GBxCart, derived from FlashGBX USB protocol implementation.
- [gb_camera](https://github.com/neppermintp/gb_camera) by neppermintp, a tool for managing GameBoy Camera dumps.
- [pocket-camera-save-parser](https://github.com/egorkaru/pocket-camera-save-parser) by egorkaru, a parser for Pocket Camera & Game Boy Camera save file.
- [Py Gbcam Extractor](https://gitlab.com/DasMoorhuhn/py-gbcam-extractor) by DasMoorhuhn, yet another Gameboy Camera savestate extratcor.
 
## Pixels art tools
- [Gameboy Camera Frame Editor](https://github.com/nilltronic/Gameboy_Camera_Frame_Editor) by nilltronic, a "quick and dirty" way of designing your own Gameboy camera frames, without the need of image editing software.
- [Gameboy Camera Wi-Fi Printer Homepage](https://github.com/nilltronic/wifiprinter) by nilltronic, Gameboy camera Wi-Fi printer webpages.
- [Gallery for Gameboy Camera](https://github.com/ljvmiranda921/gallery) by ljvmiranda921, online showcase of photos using the Game Boy Camera. Looks neat in the example.
- [The Game Boy Camera Picture Extractor](https://github.com/tjcouch1/game-boy-camera-picture-extractor) by tjcouch1, Extracts and cleans a Game Boy Camera image from a screen capture. Very active project.
- [GB Cam Formatter](https://github.com/baronunread/gbcam-formatter) by baronunread, bulk-format Game Boy Camera photos in [your browser](https://baronunread.github.io/gbcam-formatter/). Runs entirely client-side. No uploads, no server.
- [Contact Sheet](https://github.com/cristofercruz/gb-gallery-plugin-contact-sheet) by cristofercruz, a [GB‑Printer Web](https://github.com/HerrZatacke/gb-printer-web) plugin that let you arrange a selection of images into a single contact sheet (a grid of numbered thumbnails) and download it as PNG / JPG / WebP.
- [Game Boy Camera processing](https://github.com/AnnetteBalaschak/Joey-Jr-Game-Boy-Camera-Processing) by AnnetteBalaschak, Upscales and recolors a set of images captured on the Game Boy Camera.
- [Funtoshop](https://funtoshop.sourceforge.net/), The Game Boy Camera's Photoshop!

## Lens/shell mods
- [Game Boy Camera to CS](https://www.thingiverse.com/thing:5024326) lens mount by HerrZatacke (requires shell).
- [Game Boy Camera CS tilt shift adapter](https://www.thingiverse.com/thing:5488773) by B23N, well, self explanatory.
- [Game Boy Camera to Canon](https://www.thingiverse.com/thing:4337362) lens mount by HerrZatacke (requires shell).
- [Game Boy Camera to M42](https://www.thingiverse.com/thing:6077684) lens mount by drago (requires shell).
- [Gameboy Camera D mount](https://www.thingiverse.com/thing:4933017) adapter by W33dWiz420 (requires shell).
- [Game Boy Camera M12 lens mount](https://www.printables.com/model/488140-game-boy-camera-m12-lens-mount) by gameboycamera (requires shell). A halfball Game Boy Camera replacement for M12 lenses.
- [Gameboy Camera to Pentax-K / Canon EF](https://www.thingiverse.com/thing:3256746) adapter with shell, by lennididathing.
- [Gameboy Camera CS mount to Pentax 110](https://www.thingiverse.com/thing:5270889) lens adapter (requires shell), by gameboycamera.
- [Game Boy Camera+](https://ko-fi.com/s/9457d1cc6e) shell mod with CS mount adapter and the same in short, the [Game Boy Camera+ mini](https://ko-fi.com/s/a4d7bd649a), by 2BitToy.
- [Original Gameboy Camera shell 1:1](https://github.com/hatchman/Game-Boy-Camera-Shell) remodeling from scratch by hatchman.
- [Game Boy Macro Camera](https://github.com/gameboycamera/game-boy-macro-camera) by gameboycamera, make your own Game Boy Camera cart resized to a typical cart.
- The [Gopro mount mod](https://sebastientourneux.fr/gameboy-camera-gopro-mount/) by Sébastien Tourneux.
- [Game Boy Camera light blocker](https://www.printables.com/model/723614-game-boy-camera-light-blocker) by gameboycamera, a light blocker designed to prevent light leaks in your Game Boy Camera.
- [Game Boy Camera Focus Eye](https://www.printables.com/model/876735-game-boy-camera-focus-eye) by gameboycamera. The Focus Eye is a completely internal focus adjustment for the Game Boy Camera.
- [Game Boy Camera lens focus wrench](https://www.printables.com/model/487988-game-boy-camera-lens-focus-wrench) by gameboycamera. Simply insert the lens with sensor into the lens grip and use the focus wrench to adjust the focus.
- [iPhone XR lens to Game Boy Camera adapter](https://www.printables.com/model/574385-iphone-xr-lens-to-game-boy-camera-adapter) by gameboycamera. An adapter to convert an iPhone XR lens to the Game Boy Camera lens holder.
- [Game Boy Mini Camera](https://www.printables.com/model/488126-game-boy-mini-camera) by gameboycamera, model for the Game Boy Mini Camera shell.
- [Game Boy Camera Telescope Eyepiece Mount](https://www.printables.com/model/393325-game-boy-camera-telescope-eyepiece-mount) by Silver Sasquatch. A 1.25" eyepiece that you can use to connect a CS modded Game Boy Camera.
- [Game Boy Camera Magnetic Color and IR-Cut Filter Holder](https://www.printables.com/model/325268-game-boy-camera-magnetic-color-and-ir-cut-filter-h) by NeoRame.
- [Game Boy Camera GBA inverter](https://gameboyphoto.bigcartel.com/product/cartwheel-with-case), because taking pictures with a GBA SP sucks and money is just 0s and 1s in a bank account, this inverter is made for you, wealthy Game Boy Camera nerd !
- [Game Boy Camera IR remote](https://www.thingiverse.com/thing:5756793) by partlyhuman, with this hardware, you can remotely control any of the current alternative Game Boy Camera ROMs.

# Game Boy Printer
## Printer emulators
- The [Arduino Game Boy Printer emulator](https://github.com/mofosyne/arduino-gameboy-printer-emulator) by mofosyne, the most versatile emulator, ultra easy to build, supporting the 110 games compatible with the printer. Many open source decoders available, see the emulator overlays section.
- The [Retrospy Pixel](https://retro-spy.com/product/pixel-gameboy-printer/) is just an Arduino nano flashed with the previous project code. Just move along and [build your own](https://github.com/Raphael-Boichot/Collection-of-PCB-for-Game-Boy-Printer-Emulators) for cheap, it's easy and stays compatible with the decoder provided by Retrospy Technologies.
- The [NeoGB Printer](https://github.com/zenaro147/NeoGB-Printer) by Rafael Zenaro, autonomous printer emulator originating from the Arduino project and printing directly to an SD card and featuring Wifi support, powered by an ESP32.
- The [TinyGB Printer](https://github.com/Raphael-Boichot/The-TinyGB-Printer) by Raphael-Boichot, a demake of the NeoGB Printer on Raspberry Pi Pico. Stores images on SD card. Requires zero configuration.
- The [Pico GameBoy printer](https://github.com/untoxa/pico-gb-printer) by untoxa, originating from the [pico-webserver](https://github.com/maxnet/pico-webserver) by maxnet, supports the ultra-fast printing mode of Photo! Based on a Raspberry Pi Pico.
- The [GameBoy Camera Adapter](https://github.com/antoxa2584x/gameboy-camera-adapter) by Anton Artemov, a quite evolved fork of the Pico GameBoy printer going with [its own Android app](https://github.com/antoxa2584x/gameboy-camera-adapter-companion) and a fancy tiny PCB.
- The [WiFi GBP Emulator](https://github.com/HerrZatacke/wifi-gbp-emulator) by HerrZatacke, based on the Arduino Game Boy Printer emulator and using an ESP8266 board/Wifi, with its [dedicated PCB](https://github.com/cristofercruz/gbp-esp-shield-pcb).
- [The GBPrinter WiFi](https://github.com/N3rd1n5id3/GBPrinter-WiFi) by N3rd1n5id3, a GameBoy printer emulator which provides the received data over a wifi-connection derived from the preceding project.
- The [GBPrinter-DPU411](https://github.com/Vortetty/GBPrinter-DPU411?tab=readme-ov-file) a clone of the arduino Gameboy Printer emulator made to address a printeDPU411 Type 2 printer (or apparently any other thermal printer old enough), along with its [dedicated code fork](https://github.com/Vortetty/arduino-gameboy-printer-parser-for-DPU411TYPE2-printer). The code is now maintained [here](https://codeberg.org/WinterSys/DPU411TYPE2-Gameboy-Printer_Hardware_Pico-Software).
- The [gb-link-printer](https://github.com/stacksmashing/gb-link-printer) by stacksmashing and a [dedicated PCB](https://github.com/agtbaskara/game-boy-pico-link-board).
- Another [GBPrinterEmu](https://github.com/dj505/GBPrinterEmu) compatible with the stacksmashing board.
- The [BitBoy](https://gameboyphoto.bigcartel.com/product/bitboy), a neat Game Boy Printer emulator, printing directly to an SD card, powered by a [PIC24FJ128](https://github.com/Raphael-Boichot/Teardown-of-the-BitBoy-printer-emulator).
- The [Wifi Printer](https://www.tindie.com/products/Suicidebattery/camera-wifi-printer-for-gameboy/) on Tindie, based on ESP8266.
- The [espgbprint](https://github.com/Gaunsessa/espgbprint), an ESP8266 Gameboy Printer Emulator by Gaunsessa.
- The [Game Boy Printer emulator](https://bennvenn.myshopify.com/products/gameboy-printer-emulator-kit) by Benn Venn, based on STM32.
- The [first ever Game Boy printer emulator](https://github.com/Raphael-Boichot/A-Game-Boy-Printer-emulator-in-1998) by Martin Eyre, dating from 1998 and using a parallel port and DOS.
- An [ESP32 Game Boy Printer emulator](https://github.com/tidklaas/esp32-gameboy-printer) by tidklaas based on an [ESP8266 version](https://github.com/applefreak/esp8266-gameboy-printer) by applefreak. Also a branch based on this emulator compatible with the [Phomemo T02 printer](https://github.com/iamjackg/esp32-phomemo-gameboy-printer) by iamjackg.
- Another [ESP32 based Game Boy Printer emulator](https://github.com/arkjedrz/gb-printer), by arkjedrz. Instructions: you're on your own, good luck.
- An [ESC/POS compatible](https://github.com/xx0x/gbpxl) by xx0x, Game Boy Printer emulator and a version allowing [Bluetooth compatibility](https://github.com/CustardFlan/gbpxl-BT), by CustardFlan.
- The [super-gb-printer](https://github.com/CelestialQwert/super-gb-printer) by CelestialQwert, A Game Boy to Epson POS printer interface using a Raspberry Pi Pico and written in MicroPython.
- A [flipper Zero compatible](https://github.com/kbembedded/flipper-gb-printer) Game Boy Printer emulator by kbembedded.
- A [PIC16F18857 compatible](https://github.com/bereczistvan/pic-gb-printer) Game Boy Printer emulator by bereczistvan.
- An [M5Atom Game Boy Printer emulator](https://github.com/niccolli/m5atom_gbprinter) sending data over Wifi, by niccolli.
- A repo with [PCBs for open source printer emulators](https://github.com/Raphael-Boichot/Collection-of-PCB-for-Game-Boy-Printer-Emulators) by Raphael-Boichot.
- The [Serial Boy](https://github.com/francoiswnel/Serial-Boy) by francoiswnel, a breakout PCB to connect the serial cable to the Arduino Game Boy Printer emulator.
- A [repository](https://github.com/breadbored/Gameboy-Reverse-Engineering) containing many stuff about Game Boy reverse engineering, including an alledged functional Pi Pico printer emulator, by breadbored.
- [Game Boy Printer Web Client](https://github.com/GB-Link/gb-printer-web) by GB-Link, Game boy Printer emulator to print from GB hardware to PC, with [GBLink firmware](https://github.com/GB-Link/GBLink-Firmware).
- [vbg_printer](https://github.com/Hippocrates/vgb_printer) by Hippocrates, A very simple arduino-based implementation of the GameBoy Printer serial protocol, used to recover images from a GameBoy Camera.
  
## Emulator overlays
- The [Game Boy Printer web](https://herrzatacke.github.io/gb-printer-web/#/home) by herrzatacke, website to decode, arrange and store images from the Arduino Game Boy Printer emulator and saves. The project page is [here](https://github.com/HerrZatacke/gb-printer-web/).
- The [GBCamera-Android-Manager](https://github.com/Mraulio/GBCamera-Android-Manager) by Mraulio, an Android App for the Arduino Game Boy Printer emulator and the GBxCart, allowing to take direct control of the Game Boy Printer as well.
- Python decoders for the Arduino Game Boy Printer emulator: [CLI version](https://github.com/mofosyne/arduino-gameboy-printer-emulator/tree/master/GameboyPrinterDecoderPython), [another CLI version](https://codeberg.org/raster/Game-Boy-Camera-Dumper) by raster, [yet another CLI version](https://github.com/lennartba/gbpinter_dump2image_py) by lennartba and a [GUI version](https://github.com/CelestialQwert/game-boy-printer-gui) by CelestialQwert.
- The [Game Boy Thermal Receipt Printer](https://github.com/sudo-Eric/gameboy-thermal-receipt-printer) by sudo-Eric aims to directly target a receipt printer target (project in dev).
- A [Java application](https://github.com/lukasklinger/GameBoyPrinterReceiver) by lukasklinger for the Arduino Game Boy Printer emulator.
- A [Matlab/GNU Octave code](https://github.com/Raphael-Boichot/GameboyPrinterPaperSimulation) by Raphael-Boichot to decode images from the Arduino Game Boy Printer emulator with e-paper feature and the curated list of compatible games. e-paper feature also implemented in [this project](https://github.com/mtouzot/GameBEye) by mtouzot.
- The [gameboy-printer-emulator-client](https://github.com/LucaCorigliano/gameboy-printer-emulator-client), a client for the Game Boy Printer emulator written in C#, decoding images in real time, by LucaCorigliano.
- The [GBP-Downloader](https://github.com/HexLions/GBP-Downloader) by HexLions, browser-based tool to receive and save Game Boy Camera photos via Web Serial API — no install, just plug and print !
- A [Javascript interface](https://github.com/Jonic/gbc-printer) to decode the images from the Arduino printer emulator, by Jonic, with [dedicated website](https://gbc-printer.100yen.co.uk/). Accepts only the old packet format from early versions of the Arduino emulator.

## PC to printer interfaces
- The [PC to Game Boy Printer interface](http://furrtek.free.fr/?a=gbpcable) by Furrtek, based on a PL2303.
- The [PC to Game Boy Printer interface](https://github.com/Raphael-Boichot/PC-to-Game-Boy-Printer-interface) by Raphael-Boichot, based on an Arduino and a [Python library](https://github.com/pedro-q/GBPrint) by pedro-q to control it. A [full Python code translation with GUI](https://github.com/AKABigDinner/PC-to-GameBoy-Printer-Python) with an OLED display was also made by AKABigDinner.
- [Yet another PC to Game Boy Printer interface](https://github.com/Raphael-Boichot/Yet-another-PC-to-Game-Boy-Printer-interface) by Raphael-Boichot, based on an Arduino, uses simple commands to completely get rid of the Game Boy Printer protocol tricks.
- An [Arduino library](https://github.com/octavifs/GBPrinter) for Game Boy Printer, by octavifs.
- Another [Arduino library](https://github.com/karpour/GameBoyPrinter-Arduino) for Game Boy Printer, by karpour.
- Yet another [Arduino library](https://github.com/davedarko/GBPrinter) for Game Boy Printer, by davedarko.
- Printing on the Game Boy Printer [using an STM32F4](https://github.com/Dhole/gb-link-host) by Dhole (story [here](https://dhole.github.io/post/gameboy_serial_3/)).
- Printing on the Game Boy Printer [using an Arduino and SD shield](https://github.com/Raphael-Boichot/The-Arduino-SD-Game-Boy-Printer) by Raphael-Boichot.
- [Discord printer bot](https://github.com/Squaresweets/GBPrinter-discord-bot) by Squaresweets and the same [without the Discord code](https://github.com/KuestenKeks/pc-to-gb-printer) by KuestenKeks.
- An [Arduino interface](https://github.com/jonnop123/Gameboy_Printer_Arduino/tree/master) by jonnop123, can send images and text to the printer.
- [PocketPrinter](https://github.com/karugaru/PocketPrinter) by karugaru, a library for handling the Pocket Printer with Arduino (unfinished documentation).
- [Game Boy Lab](https://github.com/hazy2go/gameboy-lab) by hazy2go, Homebrew for the original Game Boy that runs on real hardware. Chat with Claude, print your pictures, and follow along as it gets built.
- [gb-link-usb](https://github.com/hazy2go/gb-link-usb) by hazy2go, Connect a Game Boy's link port to your computer over USB. Print from a real Game Boy straight to PNG, or watch live crypto prices from SODAX on it, with a Raspberry Pi Pico 2 W and one cut link cable.

## Game Boy Advance to printer interfaces
- [AdvancePrint](https://github.com/KyberCritter/AdvancePrint) by KyberCritter, A small, reusable Game Boy Printer driver for the Game Boy Advance.
- [GBScribe](https://github.com/KyberCritter/GBScribe) by KyberCritter, A homebrew word processor and pixel-art tool for Game Boy Advance hardware that prints to a real Game Boy Printer.
- [PixelPoach](https://github.com/KyberCritter/PixelPoach) by KyberCritter, A word processor and drawing tool for the GBA that connects to the Game Boy Printer.

## Android to printer interfaces
- [Android Boy Camera](https://github.com/DuckWader/Android-Boy-Camera) by DuckWader, turns an Android phone into a camera and image editor for the Nintendo Game Boy Printer. It can prepare authentic four-shade images, create vertical collages and send print data to a real printer through an Arduino USB adapter.

## Printer hacks
- The [Game Boy Printer sniffer](https://github.com/mofosyne/GameboyPrinterSniffer) by mofosyne, a middleman to record actual communication between a Game Boy and a printer.
- [Game Boy Printer reverse ingineering](http://furrtek.free.fr/?a=gbprinter) by Furrtek.
- [Game Boy Printer reverse ingineering](https://github.com/thebenheckshow/263-tbhs-Reverse-Engineered-Game-Boy-Printer) by Ben Heckendorn.
- The [Game Boy Printer AC adapter](http://furrtek.free.fr/?a=gbppower) for the Game Boy Printer by Furrtek, made with a washing machine full bridge rectifier.
- [Installing a 9 Volts battery into the Game Boy Printer](https://imgur.com/a/installing-nine-volt-mod-on-game-boy-printer-QOxq2EG) by unknown Reddit user. Lasts for about 100 prints.
- The [full schematic and gerbers](https://github.com/RWeick/IF-GBP-02-Gameboy-Printer) for the Nintendo Gameboy Printer PCB revision 02, by RWeick.
- The [Laser Range Finder + Game Boy Printer hack](https://www.flickr.com/photos/joesmooth/albums/72157628221975565/) by Joe Grand, prints images taken with a [laser range finder](https://grandideastudio.com/portfolio/do-it-yourself/laser-range-finder/) invented by the same author.
- [Nintendo Game Boy Printer Holster](https://www.thingiverse.com/thing:5353619) by maxdoes, this holster lets you easily carry everything you need to make cheap "instant" photos while keeping your hands free ! (the author do not specify what for).

## Printer custom libraries
- [GBDK-2020 Library for the Gameboy Pocket Printer](https://github.com/T0biasCZe/printlib2) by T0biasCZe. No Readme.md but enough examples for who knows what to do...

## ROM disassembly
- [Game Boy Printer disassembly](https://github.com/Raphael-Boichot/Game-Boy-Printer-disassembly) by Raphael-Boichot, disassembly of the Game Boy Printer, TMP87C840 Toshiba ROM version.

## Printer custom ROMs
- [GB Banner printer](https://github.com/reini1305/gb_bannerprinter) by reini1305, well, to print banners with the Game Boy Printer.
- [Snake](https://github.com/reini1305/gb_snake) by reini1305, you can print the highscore from the main screen.
- [Blarble 1290](https://8bittygames.com/blarble1290/) by Patrick Rodriguez, make your printer alive ! (works only on emulator, sadly).
- A [Game Boy Printer test ROM](https://github.com/mmuszkow/gbprinter) by mmuszkow which prints text to the printer.
- [GB Printer Emulator v1.0](https://hh.gbdev.io/game/gb-printer-emulator-v1-0), a ROM replacing the Game Boy Printer by a Game Boy display, by Jeff Frohwein.
- [GBC Windows](https://archive.org/details/gbcwindows) by Rubenretro, developped with GB Studio - A spoof of Windows 3.1 with a printer function that works, mostly.
- [QR Paint](https://bbbbbr.itch.io/game-boy-qr-paint) by bbbbbr, draw on the Game Boy and share it directly using a QR Code or a Game Boy Printer !
- [Label Boy](https://www.gameboymuseum.com/single-post/game-boy-printer-label-maker) by Dr. Marcel Pflug (?), a cool Game Boy Printer sticker software.

As more and more homebrew projects use the printer function thanks to GB Studio dedicated library and GBDK support, I'm probably still behind on the list.

## Printer paper supplier/references (non sticking)
- [Compatible thermal paper sold by retrofixes](https://www.retrofixes.com/products/gameboy-printer-paper-rolls-new)
- [SEIKO S-950 and S-951](https://mignon.hateblo.jp/entry/2021/07/01/003119), paper for Seiko Stopwatches, best known paper to use with the Game Boy Printer, difficult but not impossible to source outside of Japan (sold by packets of 3 rolls).
- [GYS 056220](https://www.conrad.fr/fr/p/gys-rouleau-056220-largeur-38-mm-longueur-6-m-2-pc-s-2108650.html), a 38 mm wide paper for French car battery testers, ultra sharp results on my own side, rolls directly entering the printer compartment, can be purchased in Europe, sold by packets of 2 rolls.
- [Tillrollking](https://www.tillrollking.co.uk/thermal-rolls) (UK) sells fresh 38 mm thermal paper roll (validated on [Reddit](https://www.reddit.com/r/Gameboy/comments/d2sq77/game_boy_printer_paper_alternative/)) by packets of 20.
- [Nakagawa Manufacturing](https://www.onlinecomponents.com/en/nakagawa-manufacturing/nap0038006-12002055.html) also produced the NAP-0038-006 and NAP-0038-009 thermal papers which are 38 mm wide (not tested on my side, minimal order is 100 rolls, a bit too much for my own use).
- Some Brothers label printers use a 38 mm thermal paper, referenced DK-22225, [available on Amazon in Europe](https://www.amazon.fr/BETCKEY-Compatible-Remplacement-Imprimantes-d%C3%89tiquettes/dp/B08Q7L2KH4) (untested).
- The KORES AR3845 also uses a [38 mm thermal paper](https://www.bruneau.fr/product/bobines-caisses-calculatrices-ar3845-38-mm-x-l-45-m-o-70-mm-1-pli-s-paquet-5/8294478), but the paper itself has no reference (untested).
- Some other close enough thermal paper references, 37 mm wide: [Exacompta 40911E](https://www.amazon.fr/EXACOMPTA-40911E-Exacompta-thermor%C3%A9tractable/dp/B07GTL4PGT?th=1), [Ultrak 499 Paper](http://www.rjh.org.uk/stopwatch/documentation/499.pdf) and [TH37-30](https://www.fruugo.co.uk/th37-30-thermal-till-rolls/p-133744763-282015943).

Some brands of 38 mm thermal papers feature pre-cut sticky labels, but based on others’ tests, these perform poorly — the paper is too thick to feed smoothly. I can’t recommend any brand for this type.

## Printer paper supplier/references (sticking)
- [Compatible thermal paper sold by ZedLabz](https://www.zedlabz.com/products/compatible-printer-paper-roll-for-nintendo-game-boy-printer-self-adhesive-4-pack-white-zedlabz). This is the only known reference with sticking paper, frequently out of stock, untested on my side.

## Shell mods
- [Game Boy Printer battery cover](https://www.printables.com/model/892919-game-boy-printer-battery-cover) by gameboycamera. 1:1 remodel of the Game Boy Printer or Game Boy Pocket Printer battery cover which is frequently lost or broken.
- [Game Boy Pocket Printer paper cover](https://www.printables.com/model/560940-game-boy-pocket-printer-paper-cover) by gameboycamera. 1:1 remodel of the Game Boy Printer or Game Boy Pocket Printer paper cover which is frequently lost or broken.

# Unclassifiable projects / dedicated art
- The [Game Boy Photo gun](https://vtol.cc/filter/works/gbg-8) by vtol, an all-in-one Camera-Printer-gun to easily commit suicide by cop.
- [The Pico Slide Show](https://github.com/Raphael-Boichot/Pico-slide-show) by Raphael-Boichot, a minimalistic and tiny digital frame showing Game Boy Camera images, made with a RP2040 Zero. It directly embeds as much as 540 images into the Raspberry Pi Pico flash memory.
- [The Mini Photo Frame](https://www.latente.it/blog/mini-photo-frame-per-gameboy-camera-con-un-esp32-c3-mini-tv-lcd-1-44/), a similar project with an ESP32 C3 Mini TV LCD 1.44.
- [The Game Boy Photo Booth](https://github.com/Staacks/there.oughta.be/tree/master/game-boy-photo-booth) by there oughta be, a mariage photobooth with a Game Boy Camera and a Game Boy Printer as main guests.
- [The GB Photo Booth](https://github.com/hitsave/gameboy-photobooth) by hitsave, a small photo booth app for the Game Boy camera, using the webcam stream from the GB Interceptor. Captures photos, composites them onto static templates, and prints to a Phomemo M04S thermal printer.
- [3d Print Game Boy Camera Photos](https://toemat.com/posts/game-boy-printer-3d/) by Thomas Renck, turns your photos into stl files ready to print !

# Social media
 ## Dedicated servers
- [Game Boy Camera Club Discord](https://discord.com/invite/eX3gFPYMNv) (about 1k+ users), a server for Game Boy Camera enthusiasts to share photos, tips and tricks, as well as Game Boy Camera projects and mods.
- [Game Boy Camera Club Telegram](https://t.me/gameboycamera) (about 100+ users), the Gameboy Camera lair for Hackers and Enthusiasts. Most big guns in the topic are yet members. Server is more or less active depending on actualities.

 ## Interesting articles/sites and miscellaneous stuff
- [Photograph Differently.](https://pierrebanwarth.com/), another way to photograph concerts and transform images made with a Game Boy Camera, from movement to physical print.
- [GameBoy Camera Telegram Bot](https://github.com/tsMartin/gameboy_camera_control) by tsMartin, a Node.js script that allows you to remotely control video and photo capture from a GameBoy Camera connected via USB.
- [Game Boy Camera+ Mod](https://gbstudiocentral.com/tips/game-boy-camera-mod/) by Martin Cremerius-Gauer, quite comprenhensive guide for this mod.
- [PicNRec for Everyone](https://nyuu.page/projects/picnrec/), by nyuu. A Linux library for interacting with the PicNRec, a CLI interface, and a GUI interface, intead of using native Windows.
- [Digitising Game Boy Camera images, the hard way](http://baccyflap.com/res/gbc/), Super Game Boy, video capture card, Linux, all that shit.
- [Messing with the Arduino emulator](https://www.retrololo.de/2025/07/12/337-arduino-gameboy-printer-emulator/), by Max Mustermann, a guy doing retro stuff and camera/printer related posts.
- [Game Boy Camera Wiki](https://funtography.online/wiki/Game_Boy_Camera_Wiki) by the Game Boy Camera Club Discord, quite comprehensive wiki about the Game Boy Camera / Game Boy Printer, quite inactive now.
- [Gameboy Camera Club www](https://github.com/gbdev/cameraclub-www), Home page of the Gameboy camera club, showing off some community content and curated zines.
- [Game Boy Camera µZine 2024](https://cameraclub.gbdev.io/uzine2024/) and [2026](https://cameraclub.gbdev.io/uzine2026/), issued by the Game Boy Camera Club Telegram and [gbdev](https://cameraclub.gbdev.io/). To be continued.
- [Gameboy Camera : the journey](https://sebastientourneux.fr/gameboy-camera-journey/) by Sébastien Tourneux.
- [Exhaustive French page](https://www.bourgognegameboy.fr/game-boy-camera/) about the Game Boy Camera, by Johndo.
- [Game Boy Camera](https://gameboyessentials.com/articles/mgb-006) by Pierre-Luc Gagné, very fun article, sarcastic as I like.
- [PetaPixel](https://petapixel.com/hack-game-boy-camera-mount-lenses/) article by David Windestal, how to Hack a Game Boy Camera to Use ‘Real’ Camera Lenses.
- [gameboymaniac.com](https://gameboymaniac.com/) by Björn, lots of tips to enhance your Game Boy Camera.
- [In Depth: The Game Boy Printer](https://shonumi.github.io/articles/art2.html) by Daniel S. Baxter, alias Shonumi. His [book](https://shonumi.github.io/books.html) is excellent.
- The mandatory [Game Boy Camera Funtography guide](https://archive.org/details/nintendofuntographyguide) on Internet Archive.
- [Pocket Camera Compilation](https://archive.org/details/CDK021), a chiptune compilation made only with Trippy-H.
- [Attack of the fluffy monster](https://odditysoft.blogspot.com/2021/12/i-made-game-on-gb-camera-and-heres-how.html) by Twarda8, the first video game made with a Game Boy Camera !
- [Secrets about the Pocket Camera](https://www.jofamo.com/blog/secrets-of-the-pocket-camera) by Jonathan Traynor, some interesting and more or less secret functions of the Pocket Camera.
- [A GB camera photo zine in a cartridge](https://lmkdots.itch.io/160x128x112) by lmk.dots.

 # What has not (yet) been done if you want to contribute
 - ~~**Disassembly of the Game Boy Camera roms.** Some behaviors of the Camera still remain unclear: how does the Game Boy Camera store the [calibration settings](https://github.com/Raphael-Boichot/Inject-pictures-in-your-Game-Boy-Camera-saves?tab=readme-ov-file#part-3-calibrating-the-sensor) in its SRAM (location of calibration data is known but conversion in registers is not), what is the protocol to exchange images between cameras (few attempts to understand were made but none of them was a success), how does the auto-exposure works (it was indirectly reverse engineered by intercepting [commands sent to sensor](https://github.com/Raphael-Boichot/Play-with-the-Game-Boy-Camera-Mitsubishi-M64282FP-sensor/tree/main/Research%20on%20real%20camera%202024) and integrated into [Photo!](https://github.com/untoxa/gb-photo) but how the code does it for real in the camer ROM is unknown), etc.~~ in progress
 - **Do a flashable Game Boy Camera with SD support because the Analogue Pocket is much too expensive.** It requires a moderate electrical engineering (CPLD typically) but totally doable. Just a matter of people + motivation + skill in the same place.
 - **Close definitively the list of Game Boy Printer compatible games.** To date [110 genuine games](https://github.com/Raphael-Boichot/GameboyPrinterPaperSimulation?tab=readme-ov-file#the-complete-and-tested-list-of-games-compatible-with-the-game-boy-printer-and-the-printer-emulator-%E3%83%9D%E3%82%B1%E3%83%83%E3%83%88%E3%83%97%E3%83%AA%E3%83%B3%E3%82%BF---%E5%AF%BE%E5%BF%9C%E3%82%BD%E3%83%95%E3%83%88) has been found but the list was never officially published by Nintendo and there is still a doubt on the list completeness, putting asside homebrews of course. Typically many games have [printer support in the code](https://github.com/Raphael-Boichot/GameboyPrinterPaperSimulation?tab=readme-ov-file#list-of-games-that-embed-a-printer-library-but-without-printer-support-for-the-player) but no documented way to access it from gameplay nor indication of printer support on the box. Of course I've consulted [tcrf](https://tcrf.net/The_Cutting_Room_Floor) for each game before giving up.
 - Oh, and I search the user manual of [this device](https://github.com/Raphael-Boichot/Teardown-of-the-LaPochee-digital-camera-module) if you have one, even a scan, You will make me an accomplished man.

Jump in Discord or Telegram groups if you want to contribute !

# Your new addiction - getting started
- **What is the best lens mod ?** Without hesitation the [Camera +](https://ko-fi.com/s/9457d1cc6e) or better, the [Camera + Mini](https://ko-fi.com/s/a4d7bd649a) CS lens mods. CS CCTV lenses are ultra common and versatile. The Camera + is a little bit wobbly with heavy lenses but if the Camera + Mini is more stable, it requires a shorter camera PCB like the [GB Mini Camera](https://github.com/Raphael-Boichot/Game_Boy_Mini_Flashable_Camera). Use nylon PA12 to 3D print if you have access to it.
- **What is the best lens to begin with a CS lens mod ?** Without hesitation a 2.8-12 mm CS lens. The actual camera lens is about 3.5 mm with a crop factor of 10 so the 2.8-12 mm starts as a 28 mm equivalent, covers the actual plastic lens (35 mm equivalent) and goes to a 120 mm equivalent zoom (boring but does the job). Large enough range to play with. After that lens, what I can advise is the 5-50 mm CS lens but tripod (or very steady hand) becomes more or less mandatory. Also remind that focusing correctly with the camera dithering is surprisingly difficult. For macro photography, just use the preceding lenses with additional C/CS rings, as much as you want.
- **What are the best Game Boy Printer Emulators ?** Two very good options, the [Pico GB Printer](https://github.com/untoxa/pico-gb-printer) (cheap), or the [TinyGB Printer](https://github.com/Raphael-Boichot/The-TinyGB-Printer) (less cheap but still cheap) derived from the excellent [Arduino version](https://github.com/mofosyne/arduino-gameboy-printer-emulator) you MUST try first in any case. The Pico GB printer has the advantage of featuring ultra fast printing with [Photo!](https://github.com/untoxa/gb-photo) and a remote control option while the TinyGB Printer inheritates the 100% compatility with any known game of the Arduino version, an autonomous recording on SD card and a cool live display showing what you print in real time. You should notice that I'm not a very big fan of ESP32 based devices, this is [why](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/security/vulnerabilities.html) (among [other reasons](https://github.com/Raphael-Boichot/Play-with-the-Game-Boy-Camera-Mitsubishi-M64282FP-sensor/tree/main/ESP32_version_beta)).

To summary, with [Photo!](https://github.com/untoxa/gb-photo) flashed on a [GB Mini Camera](https://github.com/Raphael-Boichot/Game_Boy_Mini_Flashable_Camera) into a [Camera + Mini shell](https://ko-fi.com/s/a4d7bd649a) equiped with a 2.8-12 mm CS lens, you basically have the best possible Game Boy Camera experience. Add a [TinyGB Printer](https://github.com/Raphael-Boichot/The-TinyGB-Printer) or a [Pico GB Printer](https://github.com/untoxa/pico-gb-printer) and you have an easy way to get your images in a digital format directly compatible with all social media (png). Oh, you will probably need a [GBxCart](https://www.gbxcart.com/) also.

Any question, any technical help required ? Jump to the dedidacted [Discord](https://disboard.org/fr/server/568464159050694666) or [Telegram](https://t.me/gameboycamera) groups

## This is all you need
![](/All_you_need.jpg)
(Image credit: Raphaël BOICHOT)
