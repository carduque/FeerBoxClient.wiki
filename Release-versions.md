1.6.0
* 6 and 7 Botons implemented

1.5.9
* Bulky update by default on counterpeople
* Dataplicity script
* CreateTables without boolean attributes
* Disable alerts
* Restarting every day at 3 am
* Distance Sensor removed

1.5.8
* Send status when passed from no internet to internet access
* laser_sensor_threshold new parameter
* Syslog backup script
* Scan wifi script


1.5.7
* Alerts
* Temperature and humidity sensor on port 25
* PauseBetweenMesuraments for counterpeople on PIR
* Change parameter .sh
* Cat network config.sh
* VNC enable script
* NFC Improvements (get rid of 6300)
* Backup scripts (logs and db)

1.5.6
* Bulky updates on counterpoeple
* Timeout on bulky to 600 seg
* Counter People Bulky disabled
* Clean data on counterpeople script

1.5.5
* Button 1 will be updating scripts and retrieving and executing 1 command
* LaserCounting
* Less info on log about commandExecutor
* Add AverageUptime and Uptime percentatge
* AliveRegister by ping
* tuptime
* Move command output to ServerInformationRegister
* Upload answers to Internet (x/y)
* write client version to file, so admin can take it.
* bug fixed on ctb about cleaners to be deleted
* Fixed bug starting laser

1.5.4
* Status is sending and storing CPU and Mem
* Store all info fields from Status locally


1.5.3
* lights when high push (not when down)
* log by days as default
* deploy and reboot from feerbox-admin fixed

1.5.2
* Send CounterPeople information to server
* Counter People Viewer
* apt-get install php5-sqlite

1.5.1
* CounterPeople not saving to DB
* feerbox admin web during installation
* counterPeople LCD test
* CounterPeople debug mode
* feerbox admin service always up
* deploy and reboot from feerbox-admin
* Change parameters from feerbox-admin

1.5
* MAC upload register
* Upload information to server limited to 100 answers, 100 cleaningservices, 100 MACs per minute (order by id desc)
* Button 4 send Status Information to server after 5 seconds of press
* StatusRegister include countAnswerNotUpload

1.4.5
* Moved db  to /opt/FeerBoxClient/FeerBoxClient/db  
* Upgraded pi4j and diozero libraries
* Start Client by maven
* Upgraded sqlite3 jdbc driver
* debounce to 0,7 sec
* Poll for commands always at start even command register is disabled. Execute just one next command pending.
* Don't send status when get internet to avoid errors with time forward or backward
* Changed prod log4j conf for Rolling every day and by size
* CommandExecutorEnabled time added on Status information
* ShowInternetError property added at runtime
* Closing all connections on finally statements
* Led Power On
* Scheduler pool of 6

1.3.2
* Closing first connection
* Closing status connection
* NFCReader: Parameter to show or not to show uknown NFC cards
* NFCReader: Skip Cards with less than one minute difference
* debug to error on catch blocks
* Surround all registers with try/catch blocks
* Send NFC Reference instead of Name+Surname
* Remove Cleaners from other companies after getPendingUpdates

1.3.1
* NFC remote synchronization
* Sleep on rc.local
* MAC detection
* Save status locally even if error
* Check interval between Statuses
* Order of upload answers: order by ID ASC

1.3.0
* CleaningService
* Remotly command executor
* Autocommit true
* LCD
* Configurations by environment
* at command
* Check remote commands when get internet access
* Increase AliveRegister timeout

1.2.10
* Wifi Reconnect on drop  
* log4j
* Force send status when internet connection
* Dynamic status interval
* log4j on DB
* closing streams and disconnect on URLConnection
* NFC Reader polling
* tethering lights
* Command Executor (partial)

1.2.9
* wireless power off
* Save status locally
* wireless for public thethering
* Upgrade SO
* store MICROSECONDS locally and sending to Server
* RTC support

1.2.8
* Fixed bug about multiple button

1.2.7
* Always saving answer locally, threat will answer on internet
* Send time in JSon in Spain timezone
* Status every 60 min

1.2.6
* Reboot button
* alive_lights false by default

1.2.5
* Added timeout on trying connection on startup

1.2.4
* BASE