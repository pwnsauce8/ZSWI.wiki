**Téma zadání: Měření motorických evokovaných potenciálů**
----------------------------------------------------------
**Kontakt:** Pavel Mautner mautner@kiv.zcu.cz, Tomáš Prokop prokop@kiv.zcu.cz      
**Tým:**    Jan Rychlík, Roman Kalivoda, Zhanel Mukanova 

## :sparkles: Zadání
Cílem projetu je použití lab streaming layer (LSL) protokolu na mikropočítači Rapsberry PI a ověření
jeho funkčnosti při měření motorických evokovaných potenciálů. LSL je protokol pro sběr, spojování a
časovou synchronizaci datových streamů pořízených různými zařízeními připojenými k téže síti (např.
EEG zesilovač, stimulátor, Eye tracker, aj.). API LSL protokolu je dostupné pro různé platformy a v
různých programovacích jazycích (https://github.com/sccn/labstreaminglayer). Výstupem práce bude
funkční implementace LSL protokolu a naměřené datasety od alespoň deseti různých osob. Konkrétní
programovací jazyk bude zvolen po vzájemné domluvě.      

## :sparkles: Navigace:
1. [Dokumentace](#sparkles-dokumentace-k-projektu)
2. [Celý postup řešení](#sparkles-celý-postup-řešení)
3. [Uživatelský manuál](#sparkles-uživatelský-manuál)

## :sparkles: Dokumentace k projektu
* www.draw.io - web pro tvořiní diagramu k projektu      
[Link](https://github.com/pwnsauce8/ZSWI/tree/master/Dokumenty)

## :sparkles: Celý postup řešení
1. [Raspbian installation](https://github.com/pwnsauce8/ZSWI/wiki/Raspberry-Pi-(information)#sparkles-setup-raspberry-pi-whithout-a-monitor-or-keyboard-windows--interface)
	* Step 1. SD cart formatting
	* Step 2. Write Raspbian distributive to SD card
	* Step 3. First boot Raspberry Pi 3 with PuTTY
2. [Connect Eduroam wi-fi](https://github.com/pwnsauce8/ZSWI/wiki/Raspberry-Pi-(information)#sparkles-how-to-connect-zcu-eduroam)
3. [CMake install](https://github.com/pwnsauce8/ZSWI/wiki/Raspberry-Pi-(information)#sparkles-cmake-install-version-310)
4. [Boost install](https://github.com/pwnsauce8/ZSWI/wiki/Raspberry-Pi-(information)#sparkles-boost-install-version-1651)
5. [Using pyLSL module on Raspbian](https://github.com/pwnsauce8/ZSWI/wiki/using-pyLSL-module-on-raspbian)
6. [Using SerialSender.py script for our experiment](https://github.com/pwnsauce8/ZSWI/wiki/Using-SerialSender.py-script-for-our-experiment)

## :sparkles: Uživatelský manuál

#### :diamond_shape_with_a_dot_inside: Potřebné nástroje

1. Olimex shield-ekg-emg      
> EKG/EMG deska, která umožňuje deskám Arduino ovládat elektrokardiografické nebo elektromyografické signály.

<img src="https://github.com/pwnsauce8/ZSWI/blob/master/Wiki_img/3.jpg" width="300" heigth="300">       

2. Open429Z-D     
3. 32F429IDISCOVERY     
<img src="https://github.com/pwnsauce8/ZSWI/blob/master/Wiki_img/7.jpg" width="300" heigth="300">     

4. Raspberry Pi 3 Model B     
<img src="https://github.com/pwnsauce8/ZSWI/blob/master/Wiki_img/10.jpg" width="300" heigth="300">        

5. PC s Windowsem      

#### :diamond_shape_with_a_dot_inside: Připojení

1. Máme desku `Olimex shield-ekg-emg` kde:
    * **Hnědý** vodič je analogový signál.
    * **Modrý** vodič je zem.
    * **Červený** je napájení.
2. Deska `Open429Z-D` a `32F429IDISCOVERY` jsou spojené mezi sebou.
	* **Žlutý** vodič je __s1__ odpočínková fáze (10 sec).
	* **Zelený** vodič je  __s2__ generuje se po přesáhnutí prahu EMG aktivity.
 	* Pomocí **USB** se připojíme Raspberry Pi.    

<img src="https://github.com/pwnsauce8/ZSWI/blob/master/Wiki_img/11.png" width="500" heigth="500">
	
* Piny na 5V:        
	* **PE3** = **Žlutý** vodič
	* **PE2** = **Žlutý** vodič
	* **PE4** = **Zelený** vodič
* Piny na 3.3V:     
	* **PC3** = **hnědý** vodič

3.  Raspberry Pi    
	* **SD card** se všemi potřebnými programy.
	* **Napájení**
	* **Ethernet kabel** pro odesílaní obalených protokolem LSL dát na PC.

#### :diamond_shape_with_a_dot_inside: Scénář

* Stimulace  = 2 min (120 sec)
* Klíd  = 1 min (60 sec)     
Stimulace a klíd se třikrát střídají.

> Časové intervaly lze nastavit přímo na obrazovce `32F429IDISCOVERY`.

#### :diamond_shape_with_a_dot_inside: Celý proces

Získaná data z microproceseru půjdou do Raspberry Pi, který příkazem do terminalu `sudo python3 SerialSender.py` (viz. [Using SerialSender.py script for our experiment](https://github.com/pwnsauce8/ZSWI/wiki/Using-SerialSender.py-script-for-our-experiment) ) pustí script, který obalí EEG a EMG data protokolem LSL a označí je časovou značkou. Pak data budou odeslána po síti do počítače, na kterém bude puštěn Recorder. Získaná a obalovaná data uloží do souboru.
