ESP32 AT firmware supports Ethernet commands but they have to be [enabled](https://docs.espressif.com/projects/esp-at/en/latest/esp32/Compile_and_Develop/How_to_enable_ESP_AT_Ethernet.html) in build configuration and build from sources.

The ESP32 AT firmware source only supports Ethernet PHY modules: LAN8720, IP101, DP83848 and RTL8201.  modified AT firmware supporting W5500 will be available soon.

#### WROOM with LAN8720 (basic)

[download link](https://github.com/Networking-for-Arduino/EthernetEspAT/wiki/download/esp-at-3-4-wroom-lan8720-bin.zip)

This binary is build for ESP32 WROOM with Ethernet enabled and LAN8720 selected in sdkconfig. Additionally `CONFIG_ESP_WIFI_SLP_IRAM_OPT`is turned off to prevent IRAM overflow.


#### WT32-ETH01

[download link](https://github.com/Networking-for-Arduino/EthernetEspAT/wiki/download/esp-at-34-wt32-eth01-bin.zip)

This binary is built for WT32-ETH01 board WROOM version or any ESP32 WROOM with LAN8720 with io 16 as oscillator enable pin. The AT commands UART is reconfigured to UART0 on pins io 1 and io 3. The zip includes the changed source code and configuration files. 


#### WROOM with W5500

A modified AT firmware supporting W5500 will be available soon.


