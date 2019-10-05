Support for several Odroid boards has been added to the GPIO module.

* [Odroid C1](#odroid-c1c1) *(untested)*
* [Odroid C1+](#odroid-c1c1) *(untested)*
* [Odroid C2](#odroid-c2) *(untested)*
* [Odroid XU3](#odroid-xu3) *(untested)*
* [Odroid XU4](#odroid-xu3) *(untested)*
* [Odroid N2](#odroid-n2) *(untested)*

If you encounter any problems or errors, please open a new issue and post your
logs.

<br>

Installing Odroid WiringPi requires cloning and building manually:
```shell
cd /opt
git clone https://github.com/hardkernel/wiringPi
cd wiringPi
./build
cd /opt/mqttany
```

Install the Odroid requirements by running:

```shell
pip3 install -r requirements/gpio-odroid.txt
```

| **WARNING** |
|:---:|
| Pin change interrupts will not be registered when using `SOC` pin numbering because there is a bug in HardKernel's wiringpi-python port. You can use interrupts in `BOARD` or `WIRINGPI` numbering schemes without issue. |

## Boards

### Odroid C1/C1+

![Odroid C1/C1+ 40-pin](../raw/master/wiki/gpio/odroid-c1-40.png)

![Odroid C1+ J7](../raw/master/wiki/gpio/odroid-c1p-j7.png)

### Odroid C2

![Odroid C2 40-pin](../raw/master/wiki/gpio/odroid-c2-40.png)

### Odroid XU3

| **WARNING** |
|:---:|
| Without an XU3 to test I cannot identify whether you have an XU3 or XU4 board. The XU3 model does not have the CON11 header. You must not attempt to use any of the GPIO pins on that header if you have an XU3. |

| **NOTE** |
|:---:|
| The `BOARD` pin numbering for the XU3 and XU4 is based on the Shifter Shield 40-pin connector and not the CON10 and CON11 headers. |

![Odroid XU3/4 40-pin](../raw/master/wiki/gpio/odroid-xu-40.png)

![Odroid XU3/4 CON10](../raw/master/wiki/gpio/odroid-xu-c10.png)

![Odroid XU4 CON11](../raw/master/wiki/gpio/odroid-xu4-c11.png)

### Odroid N2

![Odroid N2 40-pin](../raw/master/wiki/gpio/odroid-n2-40.png)
