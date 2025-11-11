# Smart_Light
Control LED with ESP32-C3 project from ESP32‑C3 Wireless Adventure: A Comprehensive Guide to IoT book

Connects to WiFi, sometimes uses cloud service (e.g., ESP RainMaker) to allow remote command/control. 

Uses LEDC peripheral (PWM) to control LED brightness (and colour if RGB) on ESP32-C3.

This repo contains the code example of builing a smart light from the book.

```

├── phone_app   /* This folder contains the source code of the mobile app used in the project */ 
│   ├── app_android
│   ├── app_ios
├── device_firmware  /* It contains the source code of the project and is divided into 7 project folders and a common component folder */
│   ├── 1_blink
│   ├── 2_light_drivers
│   ├── 3_wifi_connection
│   ├── 4_network_config
│   ├── 5_rainmaker
│   ├── 6_project_optimize
│   ├── 7_insights
│   └── components
└── test_case   /*It contains some test cases mentioned in the book*/
```

# Contact

If you have any suggestions or questions on Espressif published book, please contact: book@espressif.com
