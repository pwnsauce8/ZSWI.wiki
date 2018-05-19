To use pylsl module on Raspberry Pi with latest Raspbian installed we need to have pip installed.
```bash
\# apt-get install python3-pip
```

When pip is installed we can download pylsl module by running

```bash
$ pip3 install pylsl
```

Because of compatibility issue ([link](https://github.com/chkothe/pylsl/issues/1)) module will end up in error if we try to use it now. Something similar will show:
```
OSError: /usr/local/lib/python3.4/dist-packages/pylsl/liblsl32.so: cannot open shared object file: No such file or directory
```
The file liblsl32.so actually exists but is not compiled for ARM platform.

 We need to get the right .so file by either compiling whole LSL on Raspberry (which takes some time) or from FTP server:
* Download [LSL SDK zip file](ftp://sccn.ucsd.edu/pub/software/LSL/SDK/liblsl-C-C++-1.11.zip)
* unzip folder
* replace corrupted liblsl32.so file with liblsl-bcm2708.so from unzipped folder
```bash
mv <path_to>/liblsl-bcm2708.so <pylsl_path>/liblsl32.so
```
