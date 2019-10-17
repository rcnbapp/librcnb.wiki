## Archlinux

0. librcnb is now available on [aur](https://aur.archlinux.org/packages/librcnb/)
1. Install it with your favorite aur client: e.g. `sudo yay -S librcnb`

## Build from source

0. Requirements:
    - cmake: not too old
    - build-essentials: choose in your favor
1. `git clone https://github.com/rcnbapp/librcnb.git && cd librcnb`
2. `cmake .`
3. `cmake --build .`
4. `sudo cmake --install .`