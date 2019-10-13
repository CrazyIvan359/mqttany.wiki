The LED module provides an interface to control WS2812 and similar LEDs
using custom [animations](Module-LED-Animations).

Install the module requirements by running:

```shell
pip3 install -r requirements/led.txt
```

<br>

## Supported Interfaces

**[Raspberry Pi](Module-LED-Interfaces#raspberry-pi)**
- `SPI0-MOSI` on GPIO10 available on all models
- `PCM_DOUT` on GPIO21 available on B+, 2B, 3B, 3B+, and Zero
- `PWM0` on GPIO12 or GPIO18 available on B+, 2B, 3B, and 3B+
- `PWM1` on GPIO13 available on B+, 2B, 3B, 3B+, and Zero

<br>

## Supported LEDs:

- WS2811, WS2812, and WS2812B
- SK6812, and SK6812W

<br>

## Substitutions

The following additional substitutions are available for array topics:

*   `{array_name}` will be replaced with the array definition section name.

<br>

## Configuration

Optional settings are commented out with default values shown.

```yaml
led:

  #topic: '{module_name}'
  #anim dir: []
  #anim startup: 'test.array'
  #anim frame min: 0.01667

  array_name:
    gpio: 10
    #topic: '{array_name}'
    #type: 'WS2812B'
    count: 8
    #leds per pixel: 1
    #brightness: 255
    #color order: '{chip_default}'
    #frequency: 800 # in kHz
    #invert: false
```

### Module Settings

#### `topic`

Module topic to use for relative topics. Optional, default `{module_name}`.

#### `anim dir`

A directory or list of directories to look for custom animations in. These will
be searched for animations as well as the default directory
`/etc/mqttany/led-anim`. Optional.

#### `anim startup`

The name of an animation to play when MQTTany loads. By default it will play
the array test animation, for production you will probably want to change this
to `off`. Optional, default `test.array`.

#### `anim frame min`

The minimum animation frame length (in seconds) used by the built-in fade
animations. You may need to increase this if you see log entries indicating
frames were skipped. This is also available to custom animations as the global
variable `FRAME_MIN`. Some common values are `0.01667` for 60fps and `0.0333`
for 30fps. Optional, default `0.01667`.

<br>

### Array Definition

Array configuration section names must be unique and are used only in logging,
for the `{array_name}` substitution in topics, and when sending animation
commands via the module topic.

#### `gpio`

GPIO pin number.  
**ONLY BCM/SOC NUMBERING IS SUPPORTED**

#### `topic`

Topic for the array. Optional, default `{array_name}`.

#### `type`

LED type, can be `WS2811`, `WS2812`, `WS2812B`, `SK6812`, or `SK6812W`.
Optional, default `WS2812B`.

#### `count`

Number of pixels in the array.

#### `leds per pixel`

How many LED chips make up each 'pixel'. This allows you to have an array with
multiple LEDs being treated as a single pixel, ex. a bulb with several LEDs
that you want to address as a single pixel. Optional, default `1`.

An example: You have 10 bulbs with 3 LEDs each, set `count: 10` and
`leds per pixel: 3`. Animations will see an array of 10 LEDs, but MQTTany will
send out 30 LEDs worth of data.

#### `brightness`

Initial brightness for the array, can be in the range `0-255`. Optional,
default `255`.

#### `color order`

The order in which color information should be sent to the LEDs. If you aren't
sure what your color order is and the default is incorrect, see the
[`test.order`](Module-LED-Animations#test-order) animation for how to
determine the correct order for your LEDs. Optional, default `{chip_default}`.

#### `frequency`

**DO NOT CHANGE THIS UNLESS YOU KNOW WHAT YOU ARE DOING**  
The clock frequency in kHz for transmitting data to the LEDs. Optional,
default `800`.

#### `invert`

Invert the data signal to the LEDs, this is useful if you are using an
inverting buffer. Optional, default `false`.
