# LED Example
https://github.com/espressif/esp-idf/tree/master/examples/peripherals/ledc

# Wi-Fi Example
https://github.com/espressif/esp-idf/tree/master/examples/wifi/getting_started/station

1. [CLion](https://www.jetbrains.com/clion/download)
1. copy `~/esp/esp-if/examples/wifi/getting_started/station` to `~/esp/station`
1. open `~/esp/station` in CLion
1. open terminal
1. cd `~/esp/station`
1. rung `idf.py menuconfig`
1. select `Example Configuration`
1. select `(myssid) WiFi SSID`
1. replace `myssid` with your SSID
1. select `< Ok >`
1. select `(mypassword) WiFi Password`
1. replace `mypassword` with your Password
1. select `< Ok >`
1. select `fast scan weakest authmode (open) --->`
1. select `wpa2`
1. select `< Ok >`
1. click `< Save >`
1. press `< Ok >`
1. press `< Exit >` 3X

**Note: You should have an `~/esp/station/sdkconfig` and `~/esp/station/sdkconfig.old`**

### Run WIFI Station Example
1. cd `~/esp/station`
1. run `idf.py build`
1. run `idf.py flash`
1. run `idf.py monitor`




