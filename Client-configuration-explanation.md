* EMAIL: Not in issue
* REFERENCE: Unique name for device, like an ID
* ENVIRONMENT: Dashboard URL, to be changed only if we want to test device
* INTERNET: to test device behaviour with Internet access
* ALIVE_LIGHTS: power on leds every 2 minutes if no responses during that time
* wifi_detection: Capturing MACs by wifi USB
* wifi_interface: wifi interface where MACs are captured
* save_status_locally: (true/false) If Status is also saved locally on devide or not.
* send_status_interval: Interval in minutes to send status to dashboard
* nfc_reader_enabled: (true/false), if NFC reader has to be enabled or not (for CTB)
* lcd_active: (true/false), if LCD has to be enabled or not (for CTB)
* tethering_lights: (true/false), power on leds when feerbox-wifi is detected and connected
* enable_command_executor: (true/false), Allow device to execute saved commands sent from dashboard
* command_executor_interval: (in minutes), Interval to execute those commands saved localy and sent from dashboard
* commandqueue_register_interval: (in minutes), Interval to retrieve commands from dashboard and store them localy
* cleaning_service_enable: (true/false), Allow device to upload Cleaning services to dashboard (for CTB).
* enable_cleaner_register: (true/false), Allow device to connect to dashboard to synchronize cleaners (for CTB)
* cleaner_register_interval: (in minutes), Interval to synchronize cleaners from local to dashboard (for CTB)
* show_unkown_nfcs: (true/false), Allow device to show on LCD uknown NFCs read by NFC reader (for CTB)
* show_internet_connection_error: (true/false), In case of no connection, show error or not
* led_power_on: (true/false), Enable led always on if system is running
* mac_upload_enabled: (true/false), Allow device to upload stored MACs to dashboard
* counter_people_enabled: (true/false), Allow device to start thread to listen from counter people sensor
* 