lsusb --> list usb devices

http://chocolatechips.me/how-to-raspberry-pi-rfid-reader-kiosk-acr122u/

http://ludovicrousseau.blogspot.com.es/2010/06/pcsc-sample-in-java.html

java -Dsun.security.smartcardio.library=/usr/lib/arm-linux-gnueabihf/libpcsclite.so.1 ACR122Test


* On Raspberry 3

https://choffee.co.uk/posts/2015/01/nfc_reader_acr122_linux/

sudo apt-get install libusb-dev
wget https://bintray.com/artifact/download/nfc-tools/sources/libnfc-1.7.1.tar.bz2
tar xjf libnfc-1.7.1.tar.bz2
cd libnfc-1.7.1/
./configure --with-drivers=acr122_usb
make
sudo make install

