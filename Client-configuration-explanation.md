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
* counter_people_min_threshold: (in minutes), For distance sensor counter people, min distance to count a person passed
* counter_people_max_threshold: (in minutes), For distance sensor counter people, max distance to count entry is free
* counter_people_pause_between_mesurements: (in miliseconds), minimal time between 2 mesures for counter people
* counter_people_lcd_enabled: (true/false), Allow device to show number of people counted by counterpeople on LCD
* counter_people_laser: (true/false), Allow device to read sensor connected to GPIO for laser. Those counted people saved as a laser.
* counter_people_distancesensor: (true/false), Allow device to read people from distance sensor counterpeople.
* counter_people_debug_mode: (true/false), Add debug information in logs to read people from distance sensor counterpeople.
* monitoring_alerts: (true/false), Allow device to synchronize with dashboard about alers (not implemented yet).
* laser_sensor_threshold: (in seconds), time estimated between laser sensors.
* monitoring_internet: (true/false), Allow device to write an entry in a different log about internet connection. Not use in production.