## Archlinux

0. Add [archlinuxcn](https://www.archlinuxcn.org/archlinux-cn-repo-and-mirror/) mirror source and `sudo pacman -Syu`
1. `sudo pacman -S librcnb`

## Build from source

0. Requirements:
    - cmake: not too old
    - build-essentials: choose in your favor
1. `git clone https://github.com/rcnbapp/librcnb.git && cd librcnb`
2. `cmake .`
3. `cmake --build .`
4. `sudo cmake --install .`