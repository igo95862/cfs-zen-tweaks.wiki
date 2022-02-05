Welcome to the cfs-zen-tweaks wiki!

# Distro specific information

## OpenSUSE

OpenSUSE mounts `/usr/local` as a separated BTRFS subvolume making it not available during boot proces. It is recommended to set install prefix with `-DCMAKE_INSTALL_PREFIX=/usr` if you are compiling from source. [See this issue.](https://github.com/igo95862/cfs-zen-tweaks/issues/7)