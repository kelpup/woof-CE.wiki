Which background your puppy uses is set by the pTheme file, which is picked from a list of files in the distro specifications file. 

Backgrounds are stored as .svg files in `woof-CE/woof-code/rootfs-skeleton/usr/share/backgrounds/`. You can upload new .svg file by hitting Add File then Upload New File.  

The pTheme files are stored in `woof-CE/woof-code/rootfs-packages/ptheme/usr/share/ptheme/globals/`. The background is chosen from the list of .svg files in `woof-CE/woof-code/rootfs-skeleton/usr/share/backgrounds/` by the `PTHEME_WALL` variable. 

The pTheme is specified in the `_00build.conf` file. For example, the build configuration file for a FossaPup is in `woof-CE/woof-distro/x86_64/ubuntu/focal64/_00build.conf`. The `PTHEME` variable is equal to the pTheme the ISO is built with.
