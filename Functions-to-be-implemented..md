# Audio subsystem patches

### Improve the audio emulation to prevent game crashes (DONE)

~~A few games such as Medal of Honor Airborne, NitroStreet Racing 2 and Asphalt Nitro crash when sound is enabled, so improvements to the audio subsystem need to be made.~~

### Implement players for the "audio/amr" and "audio/mpeg" types (TODO)

Lots of games use those audio types for their files. For now, they aren't even played.


# Add missing functions needed by some games.

### Implement or stub a few more internet and Bluetooth connectivity functions

Some games use internet and bluetooth connectivity, most only check if the support is there, but nonetheless, if the files aren't present, the emulator usually crashes.

### Implement or stub some location services

Not many games use this, but ContrTerrorism 3D - Episode 3 crashes on boot in FreeJ2ME and makes J2ME_Loader ask for location permission, so there should be some kind of library for that in J2ME.


# Improve the emulator's 3D Rendering

### Implement the m3g libraries for 3D rendering (TODO)

Most 3D games use this library to render 3D graphics, so a working implementation of it would boost the emulator's compatibility immensely on 3D games.

### For later: Try to implement the MascotCapsule V3 3D libraries, currently only functional in JL-Mod.

This one isn't as widely used as m3g, i only know about some Fishlabs games that use it on their Abyss Engine (Galaxy on Fire 2, Deep 3D), also, there's not much documentation about it and the only functional implementation so far appears to be the one in JL-Mod. Nevertheless, it should be implemented some time later.