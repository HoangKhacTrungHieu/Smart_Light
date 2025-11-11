idf_component_register(SRCS "button_adc.c" "button_gpio.c" "iot_button.c"
                        INCLUDE_DIRS include
                        #PRIV_REQUIRES adc_cali adc_cali_scheme)
			REQUIRES driver esp_timer
			PRIV_REQUIRES esp_adc  esp_driver_gpio)
