# LED Example
https://github.com/espressif/esp-idf/tree/master/examples/peripherals/ledc


# Wi-Fi Example
https://github.com/espressif/esp-idf/tree/master/examples/wifi/scan

### Setup Project
1. [CLion](https://www.jetbrains.com/clion/download)
1. copy `~/esp/esp-if/examples/wifi/scan` to `~/esp/scan`
1. open `~/esp/scan` in CLion
1. open terminal
1. cd `~/esp/scan`
### WIFI Config Setup
1. run `idf.py menuconfig`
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

**Note: You should have an `~/esp/scan/sdkconfig` and `~/esp/scan/sdkconfig.old`**

### Run WIFI Scan Example
1. cd `~/esp/scan`
1. run `idf.py build`
1. run `idf.py flash`
1. run `idf.py monitor`
### Sample Monitor Output
```
I (513) wifi: connected with [Your SSID], channel 1, bssid = 0c:9d:db:99:9f:99
I (523) wifi: pm start, type: 1

I (1163) tcpip_adapter: sta ip: 10.3.10.61, mask: 255.255.255.0, gw: 10.3.10.1
I (1163) scan: got ip: 10.3.10.61
```




