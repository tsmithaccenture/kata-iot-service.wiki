# Espressif Setup

## Prerequisites
1. ESP-WROVER-KIT
2. Micro-USB w/ data transfer (**A charge only cable will not work**)
3. LCD light
4. Button (Or two wires)
5. Homebrew (https://brew.sh/)
6. `brew install cmake`

## Set Up
1. Follow the cMake instructions https://docs.espressif.com/projects/esp-idf/en/latest/get-started-cmake/index.html

## Mac Environment Variables Setup
1. open terminal
2. type `vim ~/.bash_profile` (use `vim ~/.zprofile` if using zsh)
3. type `i` to insert
4. paste the following
```
export PATH=$HOME/esp/xtensa-esp32-elf/bin:$PATH
export IDF_PATH=~/esp/esp-idf
export PATH="$IDF_PATH/tools:$PATH"
```
5. press `esc`
6. type `:wq`

**Note: Be sure to open a new bash window to pick up the new PATH variables.**

## Gotchas
1. Skip [Step 7](https://docs.espressif.com/projects/esp-idf/en/latest/get-started-cmake/index.html#step-7-configure)
2. For [Step 9](https://docs.espressif.com/projects/esp-idf/en/latest/get-started-cmake/index.html#step-9-flash-onto-the-device) leave off the port and baud (example: `idf.py build`)
