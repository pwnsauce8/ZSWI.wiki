## Author: Christian A. Kothe

[EN]
 [The lab streaming layer (LSL)](https://github.com/sccn/labstreaminglayer.git) is a system for the unified collection of measurement time series in research experiments that handles both the networking, time-synchronization, (near-) real-time access as well as optionally the centralized collection, viewing and disk recording of the data.         
[CZ]
...


How to Install
--------------

### :sparkles:  Linux
[EN] 
#### Toolchain
* Clang 3.5
* GCC 6.2

#### Prerequisites
* CMake `sudo apt install cmake`
* Boost	`sudo apt-get install libboost-dev`
* Qt 	`sudo apt-get install qtbase5-dev`

#### Build instructions
1. extract the zip file or clone the repository (git clone https://github.com/sccn/labstreaminglayer.git)
2. ...


#### :diamond_shape_with_a_dot_inside: (Install only for Python)
1. Download and install Python3 (Python might already be installed on your computer. Type `python3 --version` to check if you have Python version 2 or 3 installed)
2. Download `pip3` for search `pylsl`
3. Download and install with `sudo pip3 install pylsl`
4. The path to the LSL can be found by Terminal
```
$ python3
Python 3.5.2 (default, Nov 23 2017, 16:37:01) 
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import pylsl
>>> pylsl
<module 'pylsl' from '/usr/local/lib/python3.5/dist-packages/pylsl/__init__.py'>
>>> 
```

### Receive Data from keyboard, audio and mouse
.....


[CZ] 
#### Potřebné nástroje
* Clang 3.5
* GCC 6.2

#### Náležitosti (rekvizita)
* CMake `sudo apt install cmake`
* Boost	`sudo apt-get install libboost-dev`
* Qt 	`sudo apt-get install qtbase5-dev`

#### Instrukce
1. extract the zip file or clone the repository (git clone https://github.com/sccn/labstreaminglayer.git)
2. ...

#### :diamond_shape_with_a_dot_inside: (Instalace jenom pro Python)
1. Stáhnout a nainstalovat Python3 (pravděpodobně, Python už může být nainstalovan. Zjistit to můžete příkazem `python3 --version` pro kontrolu verzi Pythonu)
2. Nainstalujte `pip3` pro hledání `pylsl`
3. Nainstalovat `pylsl` můžete příkazem `sudo pip3 install pylsl`
4. Cestu k `pylsl` můžete zjistit příkazem
```
$ python3
Python 3.5.2 (default, Nov 23 2017, 16:37:01) 
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import pylsl
>>> pylsl
<module 'pylsl' from '/usr/local/lib/python3.5/dist-packages/pylsl/__init__.py'>
>>> 
```
### :sparkles:  Windows 
#### Toolchain
* Visual Studio 2015 (alternate), or Visual Studio 2017

#### Prerequisites
* CMake
* Boost
* Qt

#### Build instructions
1. extract the zip file or clone the repository (git clone https://github.com/sccn/labstreaminglayer.git)
2. ...
