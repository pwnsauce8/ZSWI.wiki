* make sure python3 is installed (should be installed automatically on Raspbian OS)
* cd to script folder
* install pySerial and pyLSL module with pip3 and [a check correct lsl library is used](using\ pyLSL\ module\ on\ raspbian.md)
* find correct serial input device:
```bash
$ dmesg | grep tty
```
OR
```bash
$ dmesg | tail
```
look for something like /dev/ttyUSBX (X is number of desired device)
* start script with (root privileges might be needed for reading device):
```bash
$ sudo python3 SerialSender.py
```
* when prompted enter location of desired serial device (e.g. "/dev/ttyUSB0")
* script should start reading data from serial device and push them to LAN via LSL protocol. Script can be terminated with CTRL+C.
