Because of the real-time nature of controlling WS281x and similar LEDs, this
module does not provide direct control of them over MQTT. Instead it controls
them with special Python functions called *animations* that are triggered via
MQTT. There are a handful of built-in animations and you can write any number
of custom animations for your application.

- [Triggering Animations](#triggering-animations)
  - [Message Content](#message-content)
  - [Module Topic](#module-topic)
  - [Array Topic](#array-topic)
  - [Array + Animation Topic](#array--animation-topic)
- [Built-in Animations](#built-in-animations)
  - [`on`](#on)
  - [`off`](#off)
  - [`set.brightness`](#setbrightness)
  - [`set.array`](#setarray)
  - [`set.pixel`](#setpixel)
  - [`fade.on`](#fadeon)
  - [`fade.off`](#fadeoff)
  - [`fade.brightness`](#fadebrightness)
  - [`fade.array`](#fadearray)
  - [`fade.pixel`](#fadepixel)
  - [`test.order`](#testorder)
  - [`test.array`](#testarray)
- [Custom Animations](#custom-animations)
  - [Location](#location)
  - [Naming](#naming)
  - [Looping](#looping)
  - [Signature](#signature)
  - [`array` Object](#array-object)
  - [Globals](#globals)
    - [`log`](#log)
    - [`FRAME_MIN`](#framemin)
    - [`parse_color`](#parsecolorarray-cnone-r-1-g-1-b-1-w-1-pixelnone)
    - [`parse_pixel`](#parsepixelarray-p)

<br>

## Triggering Animations

Animations can be triggered by sending an MQTT message to any of 3 topics. The
message may be blank, depending on which topic you send it to, or contain some
parameters to modify the queuing and behavoir of the animation.

### Message Content

If the message is not blank, it must be JSON data.

```python
{
    "array": "ARRAY_NAME",      # required for messages to module topic
    "anim": "ANIMATION_NAME",   # required for messages to module or array topic
    "priority": 1,
    "repeat": 1,
    "arg": "value"              # any additional arguments for animation
}
```

#### `array`

The name of the array to trigger the animation for. Used only for messages to
the module topic.

#### `anim`

The name of the animation (ex. `"test.array"`) to trigger. Used for messsages
to the module topic or array topic.

#### `priority`

The priority with which to process the animation. Can be `2`, run immediately
cancelling running animation and skipping all queued animations; `1`, add to
queue and cancel only infinite-loop (`repeat: 0`) animations; or `0`, add to
queue and wait until all animations ahead of this one have finished. Note that
priority `0` animations sent to an array following an animation with
`repeat: 0` will never be run. Optional, default `1`.

#### `repeat`

How many times to repeat the animation, can be any positive integer, `0` means
repeat infinitely until cancelled. Optional, default `1`.

#### `arg`

Any other values will be passed to the animation function when called.

### Module Topic

You can send a JSON message to the module topic to trigger an animation, it
must contain the `array` and `anim` fields.

```text
topic: hostname/led
```
```python
{
    "array": "my_array",
    "anim": "test.array",
    "repeat": 2
}
```

Will trigger the `test.array` animation for the array `my_array` with priority
`1` and repeat twice.

### Array Topic

You can send a JSON message to the array's topic, it must contain the `anim`
field. Example:

```text
topic: hostname/led/my_array
```
```python
{
    "anim": "off",
    "priority": 2
}
```

The above message will trigger the `off` animation for the array `my_array` and
cancel any running or queued animations ahead of it.

### Array + Animation Topic

You can also send a message to the array's topic plus the name of the
animation. This is the only time the message may be empty, if there are no
arguments and default options are desired. Example:

```text
topic: hostname/led/my_array/test.order
```
```python
{

}
```

Will trigger the `test.order` animation for the array `my_array` with the
defaults priority `1` and repeat `1`.

<br>

## Built-in Animations

Several animations are included in the module to cover some basic operations
and serve as examples to get you started writing your own animations.

### `on`

This simply turns all channels on every LED to maximum.

```python
def anim_on(array, cancel, **kwargs):
    """
    Turns on the array
    """
    for i in range(array.count):
        array.setPixelColorRGB(i, 255, 255, 255, 255)
    array.show()
```

Here we are just iterating over all the LEDs in the array and setting their
RGBW values to maximum. `array.count` tells us how many pixels are in the
array.

### `off`

This does the same the operation as `on` but sets all channels to `0` on each
pixel.

### `set.brightness`

This sets the brightness value for the array and shows how to use an argument.

```python
def anim_set_brightness(array, cancel, **kwargs):
    """
    Sets the array brightness
    """
    brightness = kwargs.get("brightness", None)

    if brightness is None:
        log.warn("set.brightness: Missing argument 'brightness'")
        return

    array.setBrightness(int(brightness))
    array.show()
```

As you can see above we are verifying that we got the `brightness` argument.
No argument checking is done by the LED module when calling animations, you
must do this in the animation function.

Example message to trigger this animation:

```python
{
    "anim": "brightness",
    "brightness": 128
}
```

### `set.array`

Allows you to set the entire array to a specific color. Repeat values other
than `1` have no effect. Color values can be provided as a list, a hex color,
or the individual components.

```python
# As list of components
    "color": [red, green, blue, white]

# As hex string (prefix '#' or '0x')
    "color": "#RRGGBB" # or "#WWRRGGBB"

# As color components, all optional with default 0
    "red": 255,
    "green": 255,
    "blue": 255,
    "white": 255
```

### `set.pixel`

Allows you to set a pixel or range of pixels to the specified color. Color
arguments are the same as [`set_array`](#setarray), the `pixel` argument may be
a single pixel index, a range as string, or a list of indices, ranges, 2-tuples
of *[start, count]*, or any combination thereof.

```python
# single index
    "pixel": 2

# range string
    "pixel": "4-6"

# list
    "pixel": [
        2,      # pixel 2
        "4-6",  # pixels 4, 5 and 6
        [10, 5] # pixels 10, 11, 12, 13, and 14
    ]
```

### `fade.on`

Same as `on` animation, but fades each pixel from its current color to fully
on. By providing the optional argument `duration` you can specify the length of
the animation in fractional seconds, the step for each channel and frame length
will be adjusted to fit the animation into the specified amount of time. If
`duration` is not provided the animation will run with a frame count equal to
the largest difference for any color channel in the entire array and the
minimum frame length.

### `fade.off`

Same as `off` animation but fades each pixel from its current color to fully
off. See the `duration` argument in `fade.on`.

### `fade.brightness`

This animation is the same as `set.brightness` but will fade the brightness to
the new value. See the `duration` argument in `fade.on`.

### `fade.array`

This sets a new color for the entire array, the same as `set.array`, but will
fade each pixel from its current color to the new one. See the `duration`
argument in `fade.on`.

### `fade.pixel`

This sets a new color for the specified pixels, the same as `set.pixel`, but
will fade each pixel from its current color to the new one. See the `duration`
argument in `fade.on`.

### `test.order`

This animation is used to help determine the byte order for the colors used by
your LEDs. To use it, set your `color order` to `'RGB'` and trigger this
animation via MQTT. It will turn on 6 pixels, if the color order is actually
RGB you will see one red, two green, and three blue. If this is not what you
see, then the number of pixels of each color tell you where in the color order
that color goes.

Ex. If you have 1 green, 2 red, and 3 blue pixels on, then the color order is
GRB.

### `test.array`

This is an animation used to test the entire array. It draws a rainbow across
the entire array and slides the colors along the array, it then quickly fades
on then off the white channel if present.

```python
    # fade white up then down
    j, step = 1, 1
    array.brightness = 255
    while not cancel.is_set() and j > 0:
        for i in range(array.count):
            array.setPixelColorRGB(i, 0, 0, 0, j)
        array.show()
        time.sleep(0.01)
        j += step
        if j > 32: step = -1

    array.anims["off"](array, cancel)
```

In the above excerpt we can see that each step is checking if
`cancel.is_set()`. If you have an animation that is not a single step like the
`on` or `off` animations, you need to check for it being cancelled. If
`cancel.is_set()` returns `True`, your animation should stop what it is doing
and return.

<br>

## Custom Animations

Custom animations are just Python functions, but they allow you to do limitless
things with your LEDs.

### Location

The default location for custom animation files is `/etc/mqttany/led-anim`,
but you can specify multiple other locations using the `anim dir` option in the
config file.

### Naming

Only functions with names starting with `anim_` will be imported as animations.
They will be added to the animation dictionary as `filename.func_name`,
`func_name` will have the `anim_` prefix removed.

Ex. An animation function called `anim_blink` in a file named `example.py` will
be known as `example.blink` when triggering via MQTT or from other animations.

### Looping

Animation functions should not loop to repeat the same action themselves, this
is done by the animation manager for the array based on the `repeat` parameter.
Animation functions should **NEVER** run an infinite loop, always use
`repeat: 0` to accomplish this.

### Signature

Your animation function must have the following signature for it to work
reliably:

```python
def anim_blink(array, cancel, **kwargs):
```

#### `array`

This is the LED array object subclassed from `baseLED`. All operations to
change the LEDs are done using this object. See [Array Object](#array-object)
for details.

#### `cancel`

This is a `threading.Event` object that is used to signal to a running
animation that it should stop what it is doing and return as soon as possible.

#### `**kwargs`

You should always use `**kwargs` instead of specific keyword arguments because
no introspection is done by the LED module to see if all arguments have been
provided.

Arguments can be pulled from `kwargs` without errors if they don't exist using
`get(key, default)`. You can provide defaults or later check if all required
arguments have been provided.

```python
value = kwargs.get("key", None) # sets 'value' to None if 'key' is not in 'kwargs'
```

### `array` Object

The `array` object provides methods to get information about and set LED
colors. The `array` object received will be subclassed from
`modules.led.array.baseArray`.

#### `show()`

Outputs the current state of LEDs in memory. This should be called when you are
done setting LEDs and want to display those changes on the physical array.

#### `setPixelColorRGB(pixel, red, green, blue, white=0)`

Sets the specified `pixel` to the provided `red`, `green`, `blue`, and `white`
values given.

#### `getPixelColorRGB(pixel)`

Returns an object with `red`, `green`, `blue`, and `white` properties
representing the pixel color.

#### `setPixelColor(pixel, color)`

Sets the specified `pixel` to a 24-bit `RRGGBB` or 32-bit `WWRRGGBB` value.

#### `getPixelColor(pixel)`

Returns a 24-bit `RRGGBB` or 32-bit `WWRRGGBB` value representing the pixel
color.

#### `setBrightness(brightness)`

Sets the brightness for the array. Also available as the property `brightness`.

#### `getBrightness()`

Returns the current brightness for the array. Also available as the property
`brightness`.

#### `numPixels()`

Returns the number of pixels in the array. Also available as the property
`count`.

#### `numColors()`

Returns the number of color channels (3 for RGB or 4 for RGBW). Also available
as the property `colors`.

#### `brightness`

Can be use to get or set the array brightness.

#### `count`

Returns the number of pixels in the array.

#### `colors`

Returns the number of color channels (3 for RGB or 4 for RGBW).

#### `anims`

Is a dictionary containing all known animations. You can use this to run other
animations by name from within your animation function. For example setting the
array off after your animation finishes:

```python
array.anims["off"](array, cancel)
```

### Globals

Some useful values and functions are inserted into the globals for all
animations and can be used as if they had been defined or imported in your
animation file.

#### `log`

This gives you a logger that logs to `mqttany.led.anim` for outputting log
messages. It is recommended to preface your log entries with `example.anim:` so
that you know which function made the entry.

#### `FRAME_MIN`

The configuration value `anim frame min` is made available as `FRAME_MIN` to
help with the frame timing of animations. See the built in fade animations to
see how you might use this value.

#### `parse_color(array, c=None, r=-1, g=-1, b=-1, w=-1, pixel=None)`

This function can be used to determine a 24/32-bit color from the animation
arguments `color`, `red`, `green`, `blue`, `white` as used in the
[`set_array`](#setarray) animation. If `pixel` is provided, any component with
a value of `-1` (must provide at least 1 new value) will use the current
channel value from the specified pixel. It will return `None` if it cannot
determine a color from the values provided.

#### `parse_pixel(array, p)`

This can be used to parse various pixel range arguments as used with the
`pixel` argument for the [`set_pixel`](#setpixel) animation. It will return a
list of all pixel indices specified or an empty list if it is unable to parse
the input. Pixels may be specified in any of the following ways:

```python
# single index
    "pixel": 2

# range string
    "pixel": "4-6"

# list
    "pixel": [
        2,      # pixel 2
        "4-6",  # pixels 4, 5 and 6
        [10, 5] # pixels 10, 11, 12, 13, and 14
    ]
```
