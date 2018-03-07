Connect to device by SSH:

1. sudo apt-get update
2. sudo apt-get install ppp usb-modeswitch usb-modeswitch-data
3. sudo nano /etc/usb_modeswitch.d/12d1:1f01

`# Huawei E353 (3.se)`

`TargetVendor=  0x12d1`
`TargetProduct= 0x1f01 `

`MessageContent="55534243123456780000000000000011062000000100000000000000000000"`
`NoDriverLoading=1`

4. sudo reboot
5. ssh again to device
6. sudo nano /etc/network/interfaces
`auto gprs`
`iface gprs inet ppp`
`provider gprs`

7. sudo nano /etc/ppp/peers/gprs
`user "emnify"`
`connect "/usr/sbin/chat -v -f /etc/chatscripts/gprs -T em"`
`/dev/ttyUSB0`
`noipdefault`
`defaultroute`
`replacedefaultroute`
`hide-password`
`noauth`
`persist`
`usepeerdns`

8. ifup gprs

Extracted from https://github.com/EMnify/doc/wiki/How-to-use-a-Huawei-E3531-in-Modem-Mode