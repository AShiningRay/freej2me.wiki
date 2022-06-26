# Implement screen rotation in FreeJ2ME's awt (maybe also sdl) frontend.

While the retroarch core can rotate its screen to be able play some touch-based games (and also a few that use something like 240x320 but in landscape, becoming 320x240), the awt frontend (and possibly the sdl one) do not.

# Make the Retroarch core build natively to Windows.

Currently, the core only builds on windows with the help of MinGW and a few other unix/GNU tools such as cygwin. But this is far from ideal and is prone to cause problems in Retroarch, that fails to load the windows core due to the heavy reliance on unix calls such as fork() and pipe().

# Audio subsystem patches

### Improve the audio emulation to prevent game crashes (DONE)

~~A few games such as Medal of Honor Airborne, NitroStreet Racing 2 and Asphalt Nitro crash when sound is enabled, so improvements to the audio subsystem need to be made.~~

### Implement players for the "audio/amr" and "audio/mpeg" types

Lots of games use those audio types for their files. For now, they aren't even played.


# Add missing functions needed by some games.

### Implement or stub a few more internet and Bluetooth connectivity functions

Some games use internet and bluetooth connectivity, most only check if the support is there, but nonetheless, if the files aren't present, the emulator usually crashes.

### Implement or stub some location services

Not many games use this, but ContrTerrorism 3D - Episode 3 crashes on boot in FreeJ2ME and makes J2ME_Loader ask for location permission, so there should be some kind of library for that in J2ME.


# Improve the emulator's 3D Rendering

### Implement the m3g libraries for 3D rendering

Most 3D games use this library to render 3D graphics, so a working implementation of it would boost the emulator's compatibility immensely on 3D games.

### For later: Try to implement the MascotCapsule V3 3D libraries, currently only functional in JL-Mod.

This one isn't as widely used as m3g, i only know about some Fishlabs games that use it on their Abyss Engine (Galaxy on Fire 2, Deep 3D), also, there's not much documentation about it and the only functional implementation so far appears to be the one in JL-Mod. Nevertheless, it should be implemented some time later.