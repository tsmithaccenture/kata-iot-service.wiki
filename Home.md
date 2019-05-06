# IoT Kata

## Prerequisites
1. ESP-WROVER-KIT
2. Micro-USB w/ data transfer (A charge only cable will not work)
3. LCD light
4. Button (Or two wires)
5. Homebrew (https://brew.sh/)
6. `brew install cmake`

## Set Up
1. Follow the cMake instructions https://docs.espressif.com/projects/esp-idf/en/latest/get-started-cmake/index.html

## Mac Environment Variables Setup
1. `vim ~/.bash_profile`
2. type `i` to insert
3. paste the following
```
export PATH=$HOME/esp/xtensa-esp32-elf/bin:$PATH
export IDF_PATH=~/esp/esp-idf
export PATH="$IDF_PATH/tools:$PATH"
```
4. press `esc`
5. type `:wq`
