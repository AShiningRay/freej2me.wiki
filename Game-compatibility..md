The current state of the games tested so far can be found below:

# Compatibility statistics

Data table | Crashes on boot | Ingame | Playable | Mostly Perfect | Perfect | \\ | Playable+ | Games in Total
-- | -- | -- | -- | -- | -- | -- | -- | --
Amount of games on each state: | 9 | 32 | 3 | 26 | 90 |   | 119 | 160
Percentage of games on each state: | 5,63% | 20,00% | 1,88% | 16,25% | 56,25% |   | 74,38% | 100,00%


# Compatibility list

Game Name | Screen resolution | Crashes on boot | Ingame | Playable | Mostly Perfect | Perfect | Description
:--------- | :----------------- | :-------------: | :--------: | :----------: | :-------------: | :--------: | :-----------
3D Formula Extreeme! | 240x320 |   | Yes |   |   |   | Freezes during the first loading screen
3D雷电-激战银河系 (3D Thunderbolt - Battle of the Galaxies) [Not really 3D] | 240x320 (portrait 320x240) |   |   |   |   | Yes | Works perfectly, needs the Nokia Control Scheme. Default rotation as 240x320 works fine
Age of Empires 3 - The Asian Dynasties | 240x320 |   |   |   |   | Yes | Pretty much perfect
Air Combat 2012 | 240x320 |   |   |   | Yes |   | Intros and menu have flickering graphics, but once you get into gameplay, it’s perfect
Air Combat 3D | 176x220, 240x320 |   | Yes |   |   |   | Works fine, but many inputs don’t work. Might be because it’s a Sony Ericsson game, for which there’s no control scheme in FreeJ2ME yet.
Air War 3D | 240x320 |   | Yes |   |   |   | Works fine until after the menus, where loading a 3D Scene fails with javax.microedition.m3g.Node.setRenderingEnable()
Alien Shooter 3D | 240x320 |   |   |   |   | Yes | Does not rely on the emulator's incomplete 3D implementation, so it works absolutely fine
Alpha Wing 2 | 240x320, 320x240 |   | Yes |   |   |   | Has some screen repaint issues in the intro, but can be skipped right into the title screen, which triggers a full repaint. After selecting the ship, the game crashes with a m3g.Node.getParent() error.
反恐尖兵 (Anti-terrorist Spiker - Counter Striker) [Metal Slug Clone] | 320x240 |   |   |   |   | Yes | Works perfectly, but spams the console with text during gameplay
Arcadius | 240x320 (portrait 320x240) |   |   | Yes |   |   | Some 2D elements do not render, like the background (Tiled Layer pops up in the java console). Most 2D elements in the menus are partially cutoff. Default rotation as 240x320 works fine
Art of War | 320x240 |   |   |   |   | Yes | Works perfectly
Art of War 2 - Liberation of Peru | 240x320 |   |   |   |   | Yes | Works perfectly
Asphalt - Urban GT | 240x320 |   |   |   |   | Yes | Graphics, controls and audio work as they should
Asphalt - Urban GT 3D | 240x320 |   | Yes |   |   |   | No 3D objects are rendered
Asphalt - Urban GT2 | 240x320 |   |   | Yes |   |   | Some elements are not rendered, with the main track road being an example
Asphalt 3 - Street Rules | 320x240 |   |   |   |   | Yes | Works perfectly, but requires the Nokia control scheme
Asphalt 3 - Street Rules 3D | 320x240 |   | Yes |   |   |   | 2D Elements are rendered, but nothing 3D shows up
Asphalt 4 - Elite Racing | 240x320 |   |   |   |   | Yes | Works perfectly
Asphalt 6 - Adrenaline | 320x240 |   |   |   |   | Yes | Works perfectly
Asphalt Nitro | 320x240, 240x320 |   |   |   | Yes |   | Almost perfect, complains about the lack of a player for audio/mpeg
Assassin's Creed | 320x240 |   |   |   |   | Yes | Works perfectly
Assassin's Creed Brotherhood | 320x240 |   |   |   |   | Yes | Works perfectly
Assassin's Creed II | 320x240 |   |   |   |   | Yes | Works perfectly
Assassin's Creed III | 320x240 |   |   |   | Yes |   | Works almost perfectly (complains about the lack of a player for audio/mpeg, possibly missing audio fx)
Assassin's Creed Revelations | 240x320, 320x240, 320x240 (Touch) |   |   |   | Yes |   | Works almost perfectly, but can’t play audio/wav files (ADPCM)
Asteroids | 320x240, 240x320 |   |   |   |   | Yes | Works perfectly
Bionic Commando Rearmed | 240x320 |   |   |   |   | Yes | Works perfectly, but requires the Nokia control scheme
Block Breaker 3 Unlimited | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly
Bomberman 3D Atomic | 240x320, 320x240 |   | Yes |   |   |   | Crashes while trying to load a stage
Bomberman Deluxe | 240x320 |   |   |   |   | Yes | Works perfectly
Bomberman Panic | 240x320, 320x240 |   |   |   | Yes |   | Everything works, but music playback is a bit wonky
Brick Breaker Revolution 3D | 240x320, 320x240 |   | Yes |   |   |   | Menus work, anything 3D doesn’t render
Brothers in Arms - Art of War | 240x320 |   | Yes |   |   |   | Works perfectly up until the parachute section, then crashes with a Canvas.repaint() error
Brothers in Arms - Earned in Blood | 240x320 |   |   |   |   | Yes | Works perfectly
Car Jack Streets | 240x320 |   |   |   | Yes |   | Almost perfect, can’t play audio/amr files
Clone 3D | 320x240 |   |   |   |   | Yes | Works perfectly, console throws a few errors, but they have no effect in the game
Colin McRae Dirt 3D | 320x240 |   | Yes |   |   |   | Works fine up until the menus, then fails to load any track with an object array NullPointerException
Contra 4 | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly
ContrTerrorism 3D | 320x240 |   |   |   | Yes |   | Works almost perfectly  (complains about the lack of a player for audio/amr, possibly missing audio fx)
ContrTerrorism 3D - Episode 2 | 320x240 |   |   |   |   | Yes | Works perfectly, console throws a few errors, but they have no effect in the game
ContrTerrorism 3D - Episode 3 | 240x320, 320x240 | Yes |   |   |   |   | Crashes at boot, no info given beyond it sending a Destroyed Notification, J2ME_Loader asks for location permission when the game loads up, so maybe it's a hint as to what needs to be implemented, although it might be something else
Crash of the Titans | 320x240 |   |   |   |   | Yes | Works perfectly.
Deep 3D | 240x320 |   | Yes |   |   |   | Gets to the menus but doesn't render any 3D elements, also complains at the lack of a player for audio/amr  (MascotCapsule V3 engine)
Doodle Escape | 320x240 |   |   |   |   | Yes | Works perfectly, there's no audio, but the game doesn't have an option to enable it, and nothing pops up in the console so i'll assume it doesn't have sound
DOOM RPG | 240x320,320x240 |   |   |   |   | Yes | Works Perfectly
DOOM II RPG | 240x320 |   |   |   |   | Yes | Works Perfectly
Driver L.A. Undercover | 320x240 |   |   |   |   | Yes | Works perfectly, needs the Nokia Control Scheme.
Driver San Francisco | 240x320, 320x240 |   |   |   |   | Yes | Works Perfectly
Duke Nukem 3D Mobile | 240x320, 320x240 |   | Yes |   |   |   | Works fine until it gets into the actual game. Nothing except duke’s hand is rendered. Can’t play audio/amr files
Dungeon Hunter 3 | 320x240 |   |   |   |   | Yes | Works Perfectly
Elven Chronicles | 320x240 |   |   |   |   | Yes | Works Perfectly
Fast and Furious 6 | 240x320, 320x240 |   |   |   |   | Yes | Works Perfectly
Fast Five The Movie - Official Game | 320x2440 |   |   |   |   | Yes | Works Perfectly
Flatout 3D | 320x240 | Yes |   |   |   |   | Crashes on boot with a StackOverflowError on lcdui.Display.setCurrent()
Flowhex | 320x240, 240x320 | Yes |   |   |   |   | Blank screen right after opening the jar file ( throws “Couldn't Load Image Data From Byte Array” in the console, but it wasn’t much of a problem on other NET Lizard games)
Galaga X | 240x320, 320x240 |   |   |   |   | Yes | Works Perfectly
Galaxy on Fire (3D) | 240x320 |   | Yes |   |   |   | Gets into the menus, but even that is followed by many render glitches. 3D objects do not render (MascotCapsule V3 engine)
Galaxy on Fire 2 (3D) | 240x320 |   | Yes |   |   |   | Works well up to the menu, then doesn't render 3D objects (MascotCapsule V3 engine)
Galazer Deluxe | 240x320, 320x240 |   |   |   | Yes |   | Works almost perfectly, complains at the lack of a player for audio/mpeg, no audio
Gangstar - Crime City | 320x240 |   |   |   |   | Yes | Works perfectly, requires the Nokia control scheme
Gangstar 2 - Kings of L.A. | 240x320, 320x240 |   |   |   |   | Yes | 240x320 works perfectly, 320x240 crashes trying to load the map, but it does that on basically all of the emulators i tested. Requires the Nokia control scheme
Gangstar 3 - Miami Vindication | 320x240 |   |   |   |   | Yes | Works perfectly, spams the console with "m_cheat:" followed by the five last movement keys pressed.
Gangstar Rio - City of Saints | 320x240 |   |   |   | Yes |   | Works almost perfectly, music playback is a bit wonky
God of War - Betrayal | 320x240 |   |   |   |   | Yes | Works perfectly
神魔争霸之炎黄至尊 (Gods and Demons of the Inferno Supreme) | 240x320 |   |   |   |   | Yes | Works perfectly
Grand Theft Auto IV Mobile (Car Jack Streets Mod) | 240x320 |   |   |   | Yes |   | Works almost perfectly, can't play audio/amr files
GT Racing 2 - The Real Car Experience | 320x240 |   |   |   |   | Yes | Works perfectly
Guitar Hero III | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly, but needs the Nokia control type
Guitar Hero 6 - Warriors of Rock | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly
Guns, Wheels and Madheads 2 | 240x320 | Yes |   |   |   |   | Fails at boot with StackOverflowError on some java2d classes, followed by many Canvas.repaint() errors
Hero of Sparta | 240x320, 320x240 |   |   |   | Yes |   | Almost perfect. Audio playback is duplicated.
Heroes Lore - Wind of Soltia | 320x240 |   |   | Yes |   |   | Works, but the input sometimes has a big delay or repeat pattern to it
Heroes Lore - Zero | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly
High Speed 3D | 320x240 |   | Yes |   |   |   | Works up until the menu screen, then freezes on the loading right after it, console has errors on m3g.Appearance.setTexture() and m3g.Mesh.getAppearance()
Jetboat 3D | 240x320, 320x240 | Yes |   |   |   |   | Freezes on the start logos, spams many Unknown Source errors at lcdui.Canvas.repaint(), notifySetCurrent() and setCurrent()
Johnny Crash Does Texas | 240x320 |   | Yes |   |   |   | Seems to work fine, but performance is abysmal
Kamikaze Robots | 240x320 |   |   |   |   | Yes | Works perfectly
Little Big City | 320x240 |   | Yes |   |   |   | Can be played for a bit, but after a few actions in the tutorial it crashes with java.lang.NullPointerException: Cannot invoke "String.equals(Object)", also fails to play audio/mpeg files
Little Big City 2 | 240x320 |   |   |   | Yes |   | Works almost perfectly, complains about the lack of a player for audio/mpeg
Lumines - Block Challenge | 240x320, 352x416 |   |   |   |   | Yes | Works perfectly
Madagasacar 2 - Escape to Africa | 240x320 |   |   |   |   | Yes | Works perfectly
Medal of Honor Airborne 2D | 240x320 |   |   |   | Yes |   | Almost perfect. Complains about the lack of a player for audio/amr
Men in Black 3 | 240x320 |   |   |   |   | Yes | Works perfectly
Micro Counter Strike | 240x320 |   | Yes |   |   |   | Crashes on the match's load screen because of a m3g.Group.addChild() error
Mission Impossible III | 320x240, 352x416 |   | Yes |   |   |   | Crashes after the intro screens with ArrayIndexOutOfBounds on the lcdui.Canvas.repaint()
Modern Combat 2 - Black Pegasus | 320x240 |   |   |   |   | Yes | Works perfectly
Modern Combat 4 - Zero Hour | 320x240 |   |   |   |   | Yes | Works perfectly
Moto GP 08 | 240x320 |   |   |   |   | Yes | Works perfectly
Moto Racing Fever 3D | 240x320, 320x240 |   | Yes |   |   |   | Menus work, freezes on the gameplay’s loading screen.
Motocross Trial Extreme | 320x240 |   |   |   | Yes |   | Works great, but can't find some audio streams
N.O.V.A. - Near Orbit Vanguard Alliance | 320x240 |   |   |   |   | Yes | Works perfectly
N.O.V.A. 3 | 320x240 |   |   |   | Yes |   | Works almost perfectly, but some wav playback errors are thrown on the console
Need For Speed - Most Wanted 2012 3D | 320x240 | Yes |   |   |   |   | Crashes at the first loading screen before the menu, throwing an ArrayIndexOutOfBoundsException at the console
Need For Speed - Pro Street 3D | 240x320 |   | Yes |   |   |   | Gets to the menu, then crashes with an error on m3g.Node.getParent() when trying to load a quick match
Need For Speed - The Run | 240x320, 320x240 |   |   |   | Yes |   | Almost perfect, complains about the lack of a player for audio/amr
NitroStreet Racing 2 | 240x320, 320x240 |   |   |   | Yes |   | Almost perfect, can't find some audio streams
Orcs and Elves | 240x320 |   |   |   | Yes |   | Almost perfect. Some audio effects don’t play when repeated. More testing needed on other emulators.
Orcs and Elves II | 320x240 |   |   |   |   | Yes | Works Perfectly
异世界豪侠幻魔传 (Otherworldly Heroic Fantasy Magic Legend) | 320x240 |   |   |   |   | Yes | Works Perfectly
Pang | 240x320 |   |   |   |   | Yes | Works pretty well, some minor console spam about key presses
Phantom Spider 3D | 240x320 | Yes |   |   |   |   | Crashes at the start with "lang.en-US Not Found" on the console
Pinball 3D Timeshock | 320x240 | Yes |   |   |   |   | Crashes at the initial loading screen with errors on multiple m3g functions as well as lcdui
Plants vs. Zombies | 400x240(landscape) Touch |   |   |   |   | Yes | Works Perfectly, needs to be rotated
Powerboat Challenge | 240x320, 320x240 |   | Yes |   |   |   | Menus work, but doesn't render anything 3D
Prince of Persia - The Two Thrones | 240x320 |   |   |   |   | Yes | Works perfectly
Prince of Persia Zero | 240x320 |   |   |   | Yes |   | Almost perfect, can’t play audio/amr files
Pyramid Bloxx | 240x320, 320x240 |   |   |   |   | Yes | Works Perfectly
Racing Fever GT 3D | 240x320, 320x240 |   | Yes |   |   |   | Menus work, but crashes with "java.lang: Cannot invoke e.a()" on the emulator screen while trying to load the actual game
R.U.S.H | 240x320, 320x240 |   | Yes |   |   |   | Menus work, but throws a NullPointerException at Vector.size i Canvas repaint() while trying to load the actual game
Rally Master Pro | 240x320, 320x240 |   | Yes |   |   |   | Menus work, but doesn't render anything 3D
Real Football 2013 | 320x240 |   |   |   | Yes |   | Almost perfect, can’t play audio/mp3 files
Real Football 2016 | 320x240 |   |   |   | Yes |   | Almost perfect, can’t play audio/amr files
Real Football 2018 | 240x320(landscape) Touch, 320x240 |   |   |   | Yes |   | The 240x320 touch one works perfectly but needs to be rotated. Standard 320x240 tries to play a stream that isn’t correctly supported yet (maybe wav ADPCM).
Resident Evil Degeneration | 240x320 |   | Yes |   |   |   | Input doesn’t seem to work correctly, appears to be a similar problem to the one faced on Heroes Lore: Wind of Soltia, but much worse.
Ridge Racer Drift | 320x240 |   |   |   | Yes |   | Works almost perfectly, narrator countdown is duplicated for some reason
Saint Stone – Knight’s Legend | 240x320 |   | Yes |   |   |   | Gets to the menu, but fails during the loading with Canvas repaint(): -1java.lang.NegativeArraySizeException: -1
圣石记II(Saint Stone II) | 320x240 |   |   |   |   | Yes | Works perfectly
Saints Row 2 | 240x320 |   |   |   | Yes |   | Works almost perfectly, complains about the lack of a player for "audio/amr"
Sega Rally 3D | 320x240 | Yes |   |   |   |   | White Screen after the audio selection screen
Shadow of Egypt 3D | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly
Shadow Walker | 240x320 |   |   |   |   | Yes | Works perfectly
Shadow Zone: Chernobyl - The Nuclear Apocalypse | 240x320 |   |   |   |   | Yes | Works perfectly
Shiver 3D | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly
Sim City Deluxe | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly, but needs the Nokia control scheme
Snake Revolution | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly
Solid Weapon 2 3D | 320x240 |   | Yes |   |   |   | Gets to the menu, but doesn't load any stage
Solid Weapon 3 - Red Gun | 320x240 |   | Yes |   |   |   | Gets to the menu, but crashes with lots of lcdui.Canvas.repaint() errors in the console
Sonic Runners Adventure | 320x240 |   |   |   | Yes |   | Almost perfect, can’t play audio/mpeg files, needs the nokia control scheme
Sonic Unleashed | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly
Soul of Darkness | 320x240 |   |   |   |   | Yes | Works perfectly
Special Force 5 – District Blood | 320x240 |   |   |   |   | Yes | Works perfectly. Some minor console spam.
Spider-Man – Toxic City | 320x240 |   |   |   |   | Yes | Works perfectly, spams many messages on the console though
Starblaster | 320x240 |   |   |   |   | Yes | Works perfectly
Star Invasion | 320x240 |   |   |   |   | Yes | Works perfectly
Stranded | 240x320 |   |   |   |   | Yes | Works perfectly
Stranded 2 – Mysteries of Time | 240x320 (portrait 320x240) |   |   |   |   | Yes | Works perfectly, default rotation works with 240x320 res
Tank-X | 320x240, 240x320, 208x208 |   |   |   |   | Yes | Works perfectly
Tetris Revolution | 320x240 |   |   |   |   | Yes | Works perfectly
The Sims 3 - Ambitions | 240x320 |   |   |   |   | Yes | Works perfectly
The Sims 3 - World Adventures | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly
The Overtaker 3D | 352x416 |   |   |   |   | Yes | Works perfectly
Thunder 2012 | 320x240 |   |   |   |   | Yes | Works perfectly, some lcdui.Image.getWidth() errors in the console, but doesn't affect the game
Time Crisis Elite | 320x240 |   |   |   |   | Yes | Works perfectly, but requires the Nokia Control Scheme
TOCA Race Driver 3 3D | 320x240 |   | Yes |   |   |   | Gets to the menu, but complains about the lack of a player for audio/amr, and shows a screen with the text "Your Handset needs to re-organize its memory. Please reload to continue play" when trying to load a track
Tom Clancy's H.A.W.X. | 320x240 |   |   |   |   | Yes | Works perfectly
Tornado Mania! 3D | 240x320, 320x240 |   | Yes |   |   |   | Menus work, but doesn't render anything 3D
Tower Bloxx – New York | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly
Tower Bloxx Deluxe 3D | 240x320, 320x240 |   | Yes |   |   |   | Menus work, but doesn't render anything 3D
Tropical Madness | 240x320 |   |   |   |   | Yes | Works perfectly
Turok | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly
魔兽远征-恶魔猎手觉醒 (Warcraft Expedition - Demon Hunter Awakening) | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly.
Wild West Guns | 320x240 |   |   |   |   | Yes | Works perfectly
Wolfenstein RPG | 320x240 |   |   |   |   | Yes | Works perfectly
X-Men Origins Wolverine | 240x320, 320x240 |   |   |   |   | Yes | Works perfectly
斩妖伏魔录 (“Zhangshi Voodoo Record”) [Metroidvania-esque game] | 240x320 |   |   |   |   | Yes | Works perfectly
斩妖伏魔录 2 (“Zhangshi Voodoo Record” 2) [Metroidvania-esque game] | 240x320 |   |   |   | Yes |   | Works almost perfectly, has some problems with lcdui setCurrent()
斩妖伏魔录 3 (“Zhangshi Voodoo Record” 3) [Metroidvania-esque game] | 240x320 |   |   |   |   | Yes | Works perfectly, needs the Nokia Control Scheme.
斩妖伏魔录 4 (“Zhangshi Voodoo Record” 4) [Metroidvania-esque game] | 240x320 |   |   |   |   | Yes | Works perfectly
Zombie Infection | 320x240 |   |   |   |   | Yes | Works perfectly
Zuma’s Revenge! | 320x240 |   |   |   |   | Yes | Works perfectly