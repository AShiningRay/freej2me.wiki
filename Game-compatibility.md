The current state of the games tested so far can be found below:

# Compatibility statistics

Data table | Problems booting | Ingame | Playable | Minor issues | Perfect | \\ | Playable+ | Games in Total
-- | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--:
Amount of games on each state: | 13 | 32 | 3 | 35 | 117 |   | 155 | 200
Percentage of games on each state: | 6,50% | 16,00% | 1,50% | 17,50% | 58,50% |   | 77,50% | 100,00%




# Compatibility list

Game Name | Screen resolution | Current Status | Description
:--------- | :----------------- | :-------------: | :-----------
2012-末日传说 (2012 - The Legend of Doomsday) | 240x320, 320x240, 640x360 | Perfect | Works perfectly (640x360 is not rotated, instead it’s an actual 640x360 framebuffer)
3D Formula Extreeme! | 240x320 | Ingame | Freezes during the first loading screen
3D雷电-激战银河系 (3D Thunderbolt - Battle of the Galaxies) [Not really 3D] | 240x320 (portrait 320x240) | Perfect | Works perfectly, needs the Nokia Control Scheme. Default rotation as 240x320 works fine
Age of Empires 3 - The Asian Dynasties | 240x320 | Perfect | Pretty much perfect
Air Combat 2012 | 240x320 | Minor issues | Intros and menu have flickering graphics, but once you get into gameplay, it’s perfect
Air Combat 3D | 176x220, 240x320 | Ingame | Works fine, but many inputs don’t work. Might be because it’s a Sony Ericsson game, for which there’s no control scheme in FreeJ2ME yet.
Air War 3D | 240x320 | Ingame | Works fine until after the menus, where loading a 3D Scene fails with javax.microedition.m3g.Node.setRenderingEnable()
Alien Shooter 3D | 240x320 | Perfect | Does not rely on the emulator's incomplete 3D implementation, so it works absolutely fine
Alpha Wing 2 | 240x320, 320x240 | Ingame | Has some screen repaint issues in the intro, but can be skipped right into the title screen, which triggers a full repaint. After selecting the ship, the game crashes with a m3g.Node.getParent() error.
反恐尖兵 (Anti-terrorist Spike - Counter Striker) [Metal Slug Clone] | 320x240 | Perfect | Works perfectly, but spams the console with text during gameplay (Plagiarizes tracks from Megaman Zero Series…)
Arcadius | 240x320 (portrait 320x240) | Playable | Some 2D elements do not render, like the background (Tiled Layer pops up in the java console). Most 2D elements in the menus are partially cutoff. Default rotation as 240x320 works fine
Armor Hero | 240x320 | Perfect | Works perfectly
Art of War | 320x240 | Perfect | Works perfectly
Art of War 2 - Liberation of Peru | 240x320 | Perfect | Works perfectly
Artic Assault 3D (yes, it’s “Artic”) | 320x240 (landscape 240x320) | Perfect | Works perfectly
Asphalt - Urban GT | 240x320 | Perfect | Graphics, controls and audio work as they should
Asphalt - Urban GT 3D | 240x320 | Ingame | No 3D objects are rendered
Asphalt - Urban GT2 | 240x320 | Playable | Some elements are not rendered, with the main track road being an example
Asphalt 3 - Street Rules | 320x240 | Perfect | Works perfectly, but requires the Nokia control scheme
Asphalt 3 - Street Rules 3D | 320x240 | Ingame | 2D Elements are rendered, but nothing 3D shows up
Asphalt 4 - Elite Racing | 240x320 | Perfect | Works perfectly
Asphalt 6 - Adrenaline | 320x240, 640x360 | Perfect | Works perfectly, 640x360 version is not rotated and actually needs to be set as 640x360
Asphalt Nitro | 320x240, 240x320 | Minor issues | Almost perfect, complains about the lack of a player for audio/mpeg
Assassin's Creed | 320x240 | Perfect | Works perfectly
Assassin's Creed Brotherhood | 320x240 | Perfect | Works perfectly
Assassin's Creed II | 320x240 | Perfect | Works perfectly
Assassin's Creed III | 320x240 | Minor issues | Works almost perfectly (complains about the lack of a player for audio/mpeg, possibly missing audio fx)
Assassin's Creed Revelations | 240x320, 320x240, 320x240 (Touch) | Minor issues | Works almost perfectly, but can’t play audio/wav files (ADPCM)
Asteroids | 320x240, 240x320 | Perfect | Works perfectly
Ben 10 – Ultimate Alien | 320x240 | Perfect | Works perfectly
Bionic Commando Rearmed | 240x320 | Perfect | Works perfectly, but requires the Nokia control scheme
Block Breaker 3 Unlimited | 240x320, 320x240 | Perfect | Works perfectly
Blood+ | 240x320 | Problems booting | Crashes on boot with a NullPointerException at String.equals(Object) on a thread… really seems to be a jar problem, needs to be tested further
Bomberman 3D Atomic | 240x320, 320x240 | Ingame | Crashes while trying to load a stage
Bomberman Deluxe | 240x320 | Perfect | Works perfectly
Bomberman Panic | 240x320, 320x240 | Minor issues | Everything works, but music playback is a bit wonky
Bounce | 128x128 | Minor issues | Some elements don’t have transparency. Besides that, it works fine.
Bounce Tales | 240x320 | Perfect | Works perfectly
Brick Breaker Revolution 3D | 240x320, 320x240 | Ingame | Menus work, anything 3D doesn’t render
Brothers in Arms - Art of War | 240x320 | Ingame | Works perfectly up until the parachute section, then crashes with a Canvas.repaint() error
Brothers in Arms - Earned in Blood | 240x320 | Perfect | Works perfectly
Bubble Bobble Evolution | 320x240 | Problems booting | Can’t boot due to a java.lang.NoClassDefFoundError exception, since it can’t find the “net/rim/device/api/system/GlobalEventListener” class
Cannon Heroes | 320x240 (landscape 240x320) | Perfect | Works perfectly
Cannon Rats | 320x240 | Perfect | Works perfectly
Car Jack Streets | 240x320 | Minor issues | Almost perfect, can’t play audio/amr files
Cars – Hotshot Racing | 320x240, 240x320, 640x360 | Minor issues | Almost perfect, can’t play audio/mpeg files or audio/wav depending on the version
Chuck Norris – Bring on the Pain | 320x240 | Perfect | Works perfectly
Clone 3D | 320x240 | Perfect | Works perfectly, console throws a few errors, but they have no effect in the game
Colin McRae Dirt 3D | 320x240 | Ingame | Works fine up until the menus, then fails to load any track with an object array NullPointerException
Contra 4 | 240x320, 320x240 | Perfect | Works perfectly
ContrTerrorism 3D | 320x240 | Minor issues | Works almost perfectly  (complains about the lack of a player for audio/amr, possibly missing audio fx)
ContrTerrorism 3D - Episode 2 | 320x240 | Perfect | Works perfectly, console throws a few errors, but they have no effect in the game
ContrTerrorism 3D - Episode 3 | 240x320, 320x240 | Problems booting | Crashes at boot, no info given beyond it sending a Destroyed Notification, J2ME_Loader asks for location permission when the game loads up, so maybe it's a hint as to what needs to be implemented, although it might be something else
Crash Nitro Kart 2 | 240x320, 320x240 | Perfect | Works perfectly
Crash of the Titans | 320x240 | Perfect | Works perfectly.
Deep 3D | 240x320 | Ingame | Gets to the menus but doesn't render any 3D elements, also complains at the lack of a player for audio/amr  (MascotCapsule V3 engine)
龙之刃-暮光传奇 (Demon Blade – Twilight Saga) | 320x240 (kinda) | Perfect | Works perfectly (plagiarizes tracks from Chrono Trigger, Megaman X, and probably many other games that I didn’t recognize the tracks from)
屠魔战记 (Demon Slayer, no relation to the manga with the same name) | 240x320 | Perfect | Works perfectly (also, what is it with chinese java games and blatant music plagiarism? This one has 2 tracks from Valkyrie Profile from the PSX right at the start)
Delta Force | 240x320 | Perfect | Works perfectly
Doodle Escape | 320x240 | Perfect | Works perfectly, there's no audio, but the game doesn't have an option to enable it, and nothing pops up in the console so i'll assume it doesn't have sound
DOOM RPG | 240x320,320x240 | Perfect | Works Perfectly
DOOM II RPG | 240X320, 352x416, 320x240, 360x640 | Minor issues | Works Perfectly, but keeps using more and more RAM until it eventually crashes due to OOM problems when audio is enabled, no matter how big the heap is (up to 2GB tested, which is a pretty insane amount for a flip phone)
Driver L.A. Undercover | 320x240 | Perfect | Works perfectly, needs the Nokia Control Scheme.
Driver San Francisco | 240x320, 320x240 | Perfect | Works Perfectly
Duke Nukem 3D Mobile | 240x320, 320x240 | Ingame | Works fine until it gets into the actual game. Nothing except duke’s hand is rendered. Can’t play audio/amr files
Dungeon Hunter – Curse of Heaven | 320x240 | Minor issues | Almost perfect, can’t play audio/amr files
Dungeon Hunter 3 | 320x240 | Perfect | Works Perfectly
Elven Chronicles | 320x240 | Perfect | Works Perfectly
Farm Frenzy | 320x240, 640x360 (touch) | Perfect | Works perfectly, 640x360 version is not rotated and actually needs to be set as 640x360
Fast and Furious 6 | 240x320, 320x240 | Perfect | Works Perfectly
Fast Five The Movie - Official Game | 320x2440 | Perfect | Works Perfectly
Flatout 3D | 320x240 | Problems booting | Crashes on boot with a StackOverflowError on lcdui.Display.setCurrent()
Flowhex | 320x240, 240x320 | Problems booting | Blank screen right after opening the jar file ( throws “Couldn't Load Image Data From Byte Array” in the console, but it wasn’t much of a problem on other NET Lizard games)
Galaga X | 240x320, 320x240 | Perfect | Works Perfectly
Galaxy on Fire (3D) | 240x320 | Ingame | Gets into the menus, but even that is followed by many render glitches. 3D objects do not render (MascotCapsule V3 engine)
Galaxy on Fire 2 (3D) | 240x320 | Ingame | Works well up to the menu, then doesn't render 3D objects (MascotCapsule V3 engine)
Galazer Deluxe | 240x320, 320x240 | Minor issues | Works almost perfectly, complains at the lack of a player for audio/mpeg, no audio
Gangstar City | 320x240 | Minor Issues | Works almost perfectly, can’t play some audio/wav files, mostly SFX. Needs the Nokia control scheme
Gangstar - Crime City | 320x240 | Perfect | Works perfectly, requires the Nokia control scheme
Gangstar 2 - Kings of L.A. | 240x320, 320x240 | Perfect | 240x320 works perfectly, 320x240 crashes trying to load the map, but it does that on basically all of the emulators i tested. Requires the Nokia control scheme
Gangstar 3 - Miami Vindication | 320x240 | Perfect | Works perfectly, spams the console with "m_cheat:" followed by the five last movement keys pressed.
Gangstar Rio - City of Saints | 320x240 | Minor issues | Works almost perfectly, music playback is a bit wonky
God of War - Betrayal | 320x240 | Perfect | Works perfectly
神魔争霸之炎黄至尊 (Gods and Demons of the Inferno Supreme) | 240x320 | Perfect | Works perfectly
Grand Theft Auto IV Mobile (Car Jack Streets Mod) | 240x320 | Minor issues | Works almost perfectly, can't play audio/amr files
Green Farm | 320x240 | Perfect | Works perfectly, needs the Nokia Control Scheme.
GT Racing 2 - The Real Car Experience | 320x240 | Perfect | Works perfectly
Guitar Hero III | 240x320, 320x240 | Perfect | Works perfectly, but needs the Nokia control type
Guitar Hero 6 - Warriors of Rock | 240x320, 320x240 | Perfect | Works perfectly
Guns, Wheels and Madheads 2 | 240x320 | Problems booting | Fails at boot with StackOverflowError on some java2d classes, followed by many Canvas.repaint() errors
Hero of Sparta | 240x320, 320x240 | Minor issues | Almost perfect. Audio playback is duplicated.
Heroes Lore - Wind of Soltia | 320x240 | Playable | Works, but the input sometimes has a big delay or repeat pattern to it
Heroes Lore - Zero | 240x320, 320x240 | Perfect | Works perfectly
High Speed 3D | 320x240 | Ingame | Works up until the menu screen, then freezes on the loading right after it, console has errors on m3g.Appearance.setTexture() and m3g.Mesh.getAppearance()
Jetboat 3D | 240x320, 320x240 | Problems booting | Freezes on the start logos, spams many Unknown Source errors at lcdui.Canvas.repaint(), notifySetCurrent() and setCurrent()
Johnny Crash Does Texas | 240x320 | Ingame | Seems to work fine, but performance is abysmal
Kamikaze Robots | 240x320 | Perfect | Works perfectly
Little Big City | 320x240 | Ingame | Can be played for a bit, but after a few actions in the tutorial it crashes with java.lang.NullPointerException: Cannot invoke "String.equals(Object)", also fails to play audio/mpeg files
Little Big City 2 | 240x320 | Minor issues | Works almost perfectly, complains about the lack of a player for audio/mpeg
Live Free or Die Hard – The Mobile Game | 320x240 | Perfect | Works perfectly
Lumines - Block Challenge | 240x320, 352x416 | Perfect | Works perfectly
Madagasacar 2 - Escape to Africa | 240x320 | Perfect | Works perfectly
Medal of Honor Airborne 2D | 240x320 | Minor issues | Almost perfect. Complains about the lack of a player for audio/amr
Men in Black 3 | 240x320 | Perfect | Works perfectly
Micro Counter Strike | 240x320 | Ingame | Crashes on the match's load screen because of a m3g.Group.addChild() error
Mission Impossible III | 320x240, 352x416 | Ingame | Crashes after the intro screens with ArrayIndexOutOfBounds on the lcdui.Canvas.repaint()
Modern Combat 2 - Black Pegasus | 320x240 | Perfect | Works perfectly
Modern Combat 4 - Zero Hour | 320x240 | Perfect | Works perfectly
Moto GP 08 | 240x320 | Perfect | Works perfectly
Moto Racing Fever 3D | 240x320, 320x240 | Ingame | Menus work, freezes on the gameplay’s loading screen.
Motocross Trial Extreme | 320x240 | Problems booting | Can't play some wav audio streams and gets stuck in a loop trying to infinitely load them on boot
Munkiki’s Castles | 96x65 | Minor issues | Works perfectly, but doesn’t play any audio, and the game’s options menu do not show up at all.
N.O.V.A. Legacy | 320x240 | Minor issues | Works perfectly, but tries to play audio/wav files, probably ADPCM
N.O.V.A. - Near Orbit Vanguard Alliance | 320x240 | Perfect | Works perfectly
N.O.V.A. 3 | 320x240 | Minor issues | Works almost perfectly, but some wav playback errors are thrown on the console
Need For Speed - Most Wanted 2012 3D | 320x240 | Problems booting | Crashes at the first loading screen before the menu, throwing an ArrayIndexOutOfBoundsException at the console
Need For Speed - Pro Street 3D | 240x320 | Ingame | Gets to the menu, then crashes with an error on m3g.Node.getParent() when trying to load a quick match
Need For Speed - The Run | 240x320, 320x240 | Minor issues | Almost perfect, complains about the lack of a player for audio/amr
Nitro Street Racing | 320x240 | Perfect | Works perfectly
Nitro Street Racing 2 | 240x320, 320x240 | Minor issues | Almost perfect, can't play some wav audio streams, also throws some exceptions about it on the console
Orcs and Elves | 240x320 | Minor issues | Almost perfect. Some audio effects don’t play when repeated. More testing needed on other emulators.
Orcs and Elves II | 320x240 | Perfect | Works Perfectly, probably suffers from the same problem as DOOM II RPG, check above.
异世界豪侠幻魔传 (Otherworldly Heroic Fantasy Magic Legend) | 320x240 | Perfect | Works Perfectly (Also plagiarizes tracks from the Megaman Zero Series… sigh)
Pang | 240x320 | Perfect | Works pretty well, some minor console spam about key presses
Phantom Spider 3D | 240x320 | Problems booting | Crashes at the start with "lang.en-US Not Found" on the console
Pinball 3D Timeshock | 320x240 | Problems booting | Crashes at the initial loading screen with errors on multiple m3g functions as well as lcdui
海盗王2 (Pirate King 2) | 320x240 | Perfect | Spams lots of messages on the console at boot, but works perfectly nonetheless.
Plants vs. Zombies | 400x240(landscape) Touch | Perfect | Works Perfectly, needs to be rotated
Powerboat Challenge | 240x320, 320x240 | Ingame | Menus work, but doesn't render anything 3D
Prince of Persia - The Two Thrones | 240x320 | Perfect | Works perfectly
Prince of Persia Zero | 240x320 | Minor issues | Almost perfect, can’t play audio/amr files
Prison Break | 240x320, 320x240 | Perfect | Works perfectly
Pyramid Bloxx | 240x320, 320x240 | Perfect | Works Perfectly
Racing Fever GT 3D | 240x320, 320x240 | Ingame | Menus work, but crashes with "java.lang: Cannot invoke e.a()" on the emulator screen while trying to load the actual game
赛车风云-经典版 (Racing Style – Classic Edition) | 320x240 | Perfect | Logs a few things on the console, but works fine, needs the Nokia control scheme
公路漂移传说 头文字D ( Road Drift Legend - Initial D) | 240x320 | Perfect | Works perfectly
R.U.S.H | 240x320, 320x240 | Ingame | Menus work, but throws a NullPointerException at Vector.size i Canvas repaint() while trying to load the actual game
Rally Master Pro | 240x320, 320x240 | Ingame | Menus work, but doesn't render anything 3D
Real Football 2013 | 320x240 | Minor issues | Almost perfect, can’t play audio/mp3 files
Real Football 2016 | 320x240 | Minor issues | Almost perfect, can’t play audio/amr files
Real Football 2018 | 240x320(landscape) Touch, 320x240 | Minor issues | The 240x320 touch one works perfectly but needs to be rotated. Standard 320x240 tries to play a stream that isn’t correctly supported yet (maybe wav ADPCM).
Resident Evil Degeneration | 240x320 | Ingame | Input doesn’t seem to work correctly, appears to be a similar problem to the one faced on Heroes Lore: Wind of Soltia, but much worse.
Ridge Racer Drift | 320x240 | Minor issues | Works almost perfectly, narrator countdown is duplicated for some reason
Roller Coaster Revolution – 99 Tracks | 320x240 | Perfect | Works perfectly
Roller Coaster Rush 3D | 240x320 | Problems booting | Fails at the initial loading screen with java.lang.NullPointerException at javax.microedition.lcdui.Display$SerialCallTimerTask.run()
Saint Stone – Knight’s Legend | 240x320 | Ingame | Gets to the menu, but fails during the loading with Canvas repaint(): -1java.lang.NegativeArraySizeException: -1
圣石记II(Saint Stone II) | 320x240 | Perfect | Works perfectly
Saints Row 2 | 240x320 | Minor issues | Works almost perfectly, complains about the lack of a player for "audio/amr"
Sega Rally 3D | 320x240 | Problems booting | White Screen after the audio selection screen
Shadow of Egypt 3D | 240x320, 320x240 | Perfect | Works perfectly
Shadow Walker | 240x320 | Perfect | Works perfectly
Shadow Zone: Chernobyl - The Nuclear Apocalypse | 240x320 | Perfect | Works perfectly
Shiver 3D | 240x320, 320x240 | Perfect | Works perfectly
Sim City Deluxe | 240x320, 320x240 | Perfect | Works perfectly, but needs the Nokia control scheme
Smash Kart Racer | 240x320, 320x240 | Perfect | Works perfectly
Snake Revolution | 240x320, 320x240 | Perfect | Works perfectly
Solid Weapon 2 3D | 320x240 | Ingame | Gets to the menu, but doesn't load any stage
Solid Weapon 3 - Red Gun | 320x240 | Ingame | Gets to the menu, but crashes with lots of lcdui.Canvas.repaint() errors in the console
Sonic Advance | 320x240 | Perfect | Works perfectly
Sonic Runners Adventure | 320x240 | Minor issues | Almost perfect, can’t play audio/mpeg files, needs the nokia control scheme
Sonic Unleashed | 240x320, 320x240 | Perfect | Works perfectly
Soul of Darkness | 320x240 | Perfect | Works perfectly
Special Force 5 – District Blood | 320x240 | Perfect | Works perfectly. Some minor console spam.
Spider-Man – Toxic City | 320x240 | Perfect | Works perfectly, spams many messages on the console though
Starblaster | 320x240 | Perfect | Works perfectly
Star Invasion | 320x240 | Perfect | Works perfectly
Stranded | 240x320 | Perfect | Works perfectly
Stranded 2 – Mysteries of Time | 240x320 (portrait 320x240) | Perfect | Works perfectly, default rotation works with 240x320 res
Super Water Bomber | 240x320, 320x240 | Perfect | Works perfectly
Tank-X | 320x240, 240x320, 208x208 | Perfect | Works perfectly
Tetris Revolution | 320x240 | Perfect | Works perfectly
The Dark Knight Rises | 320x240 | Minor issues | Works fine, but uses a lot of different audio formats, with audio/mpeg, audio/amr and audio/wav (ADPCM) being requested
The Legend of Spyro – A New Beginning | 240x320, 320x240 | Perfect | Works perfectly
The Legend of Spyro – The Eternal Night | 240x320, 320x240 | Perfect | Works perfectly
The Sims 2 – Castaway | 320x240 | Minor issues | Almost perfect, can’t play audio/amr files, needs the nokia control scheme
The Sims 3 - Ambitions | 240x320 | Perfect | Works perfectly
The Sims 3 - World Adventures | 240x320, 320x240 | Perfect | Works perfectly
The Overtaker 3D | 352x416 | Perfect | Works perfectly
Thor – The Dark World | 320x240 | Minor Issues | Works fine, but no audio since it can’t play audio/amr and audio/mp3 files
Thunder 2012 | 320x240 | Perfect | Works perfectly, some lcdui.Image.getWidth() errors in the console, but doesn't affect the game
Time Crisis Elite | 320x240 | Perfect | Works perfectly, but requires the Nokia Control Scheme
TOCA Race Driver 3 3D | 320x240 | Ingame | Gets to the menu, but complains about the lack of a player for audio/amr, and shows a screen with the text "Your Handset needs to re-organize its memory. Please reload to continue play" when trying to load a track
Tom Clancy's H.A.W.X. | 320x240 | Perfect | Works perfectly
Top Gear – The Mobile Game | 320x240 | Perfect | Works perfectly
Tornado Mania! 3D | 240x320, 320x240 | Ingame | Menus work, but doesn't render anything 3D
Tower Bloxx – New York | 240x320, 320x240 | Perfect | Works perfectly
Tower Bloxx Deluxe 3D | 240x320, 320x240 | Ingame | Menus work, but doesn't render anything 3D
Traffic Racing | 320x240 (landscape 240x320) | Perfect | Works perfectly
Tropical Madness | 240x320 | Perfect | Works perfectly
Turok | 240x320, 320x240 | Perfect | Works perfectly
魔兽远征-恶魔猎手觉醒 (Warcraft Expedition - Demon Hunter Awakening) | 240x320, 320x240 | Perfect | Works perfectly.
Wild West Guns | 320x240 | Perfect | Works perfectly
Wolfenstein RPG | 320x240 | Perfect | Works perfectly, probably suffers from the same problem as DOOM II RPG, check above.
X-Men Origins Wolverine | 240x320, 320x240 | Perfect | Works perfectly
斩妖伏魔录 (“Zhangshi Voodoo Record”) [Metroidvania-esque game] | 240x320 | Perfect | Works perfectly
斩妖伏魔录 2 (“Zhangshi Voodoo Record” 2) [Metroidvania-esque game] | 240x320 | Minor issues | Works almost perfectly, has some problems with lcdui setCurrent()
斩妖伏魔录 3 (“Zhangshi Voodoo Record” 3) [Metroidvania-esque game] | 240x320 | Perfect | Works perfectly, needs the Nokia Control Scheme.
斩妖伏魔录 4 (“Zhangshi Voodoo Record” 4) [Metroidvania-esque game] | 240x320 | Perfect | Works perfectly
Zombie Infection | 320x240 | Perfect | Works perfectly
Zuma’s Revenge! | 320x240 | Perfect | Works perfectly