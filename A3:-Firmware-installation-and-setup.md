To be able to use device, you must install and set up firmware first.

# Download firmware
Simply download source.zip from src-1.0 directory.

# Install firmware
> Before installing firmware, make sure everything is connected right way and can not short-contact! You have been warned.
* First of all, **extract source.zip and move contents to sketch folder**
* Open Arduino IDE and make **bios.ino main file**. Also import all required files.
* Select Port and Board
* Verify and upload code

Now firmware is installed. Some components may not work as excepted. That's because you have not configured it yet.

# Configuring it
Configuration could be done by editing `config.cpp` file in root of sketch folder. Here you will learn, how to configure basics...

## Memory configuration
```cpp
class memory{
      int allowLed = 0,
      int ledPin = 9,
      string mode = "LEGACY",
      int bus[9] = {1,2,3,4,5,6,7,8,9},
      int fs = 50,    //DO NOT CHANGE
},
```

### LED indication
LED will blink while writing to memory. If you did not added LED indicator, change `allowLed`'s value to 0, if else to 1. And `ledPin`'s to number of pin, where LED is connected.

### Mode
`LEGACY` means memory will be erased on power-off. `STORED` means it will not.

### Buses
Change it values, where are memory pins Qa, Qb, Qc,... attached to. Last value is CLS.