@Since feerbox version 1.5.7.3.3

1. Update client SW to version 1.5.7.3.3 or above and do any of following actions:

By web-admin:
1. Go to web-admin and check version is 1.2.4.2 or above (if not system>Update software and reboot)
2. go to System maintenance menu, "Enable VNC access"
3. open VNC client on laptop/mobile (https://www.realvnc.com/en/connect/download/viewer/)
4. type IP of feerbox device (the one you are accessing by URL)
5. Entra user: pi and password: raspberry 

By dashboard:
1. go to dashboard http://dashboard.feerbox.com
2. go to Feerbox Connect > Remotly command executor
3. Search your device and click Select
4. Select command "enabling-vnc.sh" and nothing else
5. Click submit
6. Go to web-admin and reboot device
7. Device automatically will check for commands to execute at start
8. open VNC client on laptop/mobile (https://www.realvnc.com/en/connect/download/viewer/)
9. type IP of feerbox device
10. Entra user: pi and password: raspberry


By command line:
1. Login by SSH to device
2. cd /opt/FeerBoxClient/FeerBoxClient/scripts/
3.  ./enabling-vnc.sh
4. open VNC client on laptop/mobile (https://www.realvnc.com/en/connect/download/viewer/)
5. type IP of feerbox device
6. Entra user: pi and password: raspberry

**It is preferible to reboot device when you finish your access by VNC, so service is disabled again (less MEM and CPU used)**