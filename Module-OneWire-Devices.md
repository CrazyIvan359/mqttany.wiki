
| Family | Device   | Module              |
|:------:|:-------- |:------------------- |
| `10`   | DS18S20  | [DS18x20](#ds18x20) |
| `22`   | DS1822   | [DS18x20](#ds18x20) |
| `28`   | DS18B20  | [DS18x20](#ds18x20) |
| `3B`   | DS1825   | [DS18x20](#ds18x20) |
| `42`   | DS28EA00 | [DS18x20](#ds18x20) |

<br>

## DS18x20

This device module supports several OneWire temperature sensors.

The following additional options can be used in a device configuration section:

#### `ds18x20 unit`

Unit to use for temperature readings, can be `C` for celsius or `F` for
fahrenheit. This unit will be published on `{device_topic}/unit` every time a
reading is published. Optional, default `C`.
