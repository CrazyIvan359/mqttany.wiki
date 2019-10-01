The MCP230xx module provides access to MCP23017 and MCP23008 devices over I2C.
Currently only the Raspberry Pi 3 boards are supported.

Install the module requirements by running:

```shell
pip3 install -r requirements/mcp230xx.txt
```

<br>

## Substitutions

The following additional substitutions are available for device and pin topics:

*   `{device_name}` will be replaced with the device definition section name.
*   `{device_topic}` will be replaced with the device's topic.
*   `{bus_id}` will be replaced with the device's bus id.
*   `{address:02d}` will be replaced with the device's address as a decimal number.
*   `{address:02x}` will be replaced with the device's address as a hexadecimal number.

The following additional substitutions are available for pin topics only:

*   `{pin}` will be replaced with the pin number.
*   `{pin:02d}` is the same as above, but will left pad the pin number with 0's.
*   `{pin_name}` will be replaced with the pin definition section name.
*   `{index}` will be replaced with the pin's index in the list of pin numbers,
    plus *first index*. For single pin definitions this will be blank.

<br>

## Configuration

Optional settings are commented out, default values are shown.

```yaml
mcp230xx:

  #topic: '{module_name}'
  #topic set: 'set'
  #topic get: 'poll'
  #payload on: 'ON'
  #payload off: 'OFF'
  #polling interval: 0.0

  device_section:

    bus id: ''
    address:
    chip:
    #topic: '{device_name}'

    single_pin:
      pin: 0
      #topic: '{pin}'
      #direction: 'input'
      #interrupt: 'none'    # not yet supported
      #resistor: 'off'
      #invert: false
      #initial state: '{payload_off}'

    multiple_pins:
      pin: [ 1, 2 ]
      #topic: '{pin}'
      #topic: []    # can also provide a matching list of topics
      #first index: 0
      #direction: 'input'
      #interrupt: 'none'    # not yet supported
      #resistor: 'off'
      #invert: false
      #initial state: '{payload_off}'
```

<br>

### Module Settings

#### `topic`

Module topic to use for relative topics. Optional, default `{module_name}`.

#### `topic set`

Commands to set pins configured as outputs should be sent to the pin topic plus
this topic. Default topics result in
`{root_topic}/{module_topic}/{device_topic}/{pin}/set`. Optional, default
`set`.

#### `topic get`

Any message received on the module topic, device topic, or a pin topic plus
this topic will result in the immediate publishing of the pin's state. Default
topics result in `{root_topic}/{module_topic}/poll` for all devices,
`{root_topic}/{module_topic}/{device_topic}/poll` for individual devices, and
`{root_topic}/{module_topic}/{device_topic}/{pin}/poll` for individual pins.
Optional, default `poll`.

#### `payload on`

Message content to consider as *On* (case sensitive). Optional, default `ON`.

#### `payload off`

Message content to consider as *Off* (case sensitive). Optional, default `OFF`.

#### `polling interval`

Interval in seconds to publish all pin states. Optional, default `0.0` (off).

<br>

### Device Definition

#### `bus id`

I2C bus id (ex. on a Raspberry Pi 3 this will usually be `1`).

#### `address`

7-bit device address. Can be written in hex as `0x20` to `0x27`, or in decimal
as `32` to `39`.

#### `chip`

Chip type can be either `MCP23017` or `MCP23008`.

#### `topic`

Device topic to use for relative topics. Optional, default `{device_name}`.

<br>

### Single Pin Definition

Pin configuration section names must be unique and are used only in logging and
for the `{pin_name}` substitution in topics. The following settings are for
single pin definitions:

#### `pin`

MCP230xx pin number. Device pin `A0` is `0` and pin `B7` is `15`.

#### `topic`

Topic for the pin. Optional, default `{pin}`.

#### `direction`

Pin direction, can be `input` or `output`. Optional, default `input`.

#### `interrupt`

Pin change interrupt, can be `rising`, `falling`, `both`, or `none`. Optional
default `none`.

#### `resistor`

Pin pull resistor for inputs, can be `pullup`, or `off`. Optional, default
`off`.

#### `invert`

Logic invert flag, can be `true` or `false`. Setting to `true` means that logic
*LOW = ON*. Optional, default `false`.

#### `initial state`

Intial state to set the pin to, must be one of *payload on* or *payload off*.
Optional, default `{payload_off}`.

<br>

### Multiple Pin Definition

It is also possible to define settings for several pins at the same time.
Settings from single pin definitions apply here also, except those shown below.

#### `pin`

Instead of a single pin number you can specify a list of pins.

#### `topic`

For multiple pin definitions, topic can be a single topic or a list of topics
the same length as the list of pins. An additional substitution `{index}` is
available when a list of pin numbers is given. It corresponds to the pin's
index in the list plus *first index*. Optional, default `{pin}`.

#### `first index`

Will be added to pin number's index in the list of pins when subsituting
`{index}` in topics. Optional, default `0`.
