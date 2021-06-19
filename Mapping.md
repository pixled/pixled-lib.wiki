# Mapping

[[Animations]] in `pixled` can be specified completely independently from the
number of leds, of from their layout. Generic spatial coordinate (`Point(x,
y)`) are used instead to define `Animations`. Indeed, a `pixled` animation is
defined as a function that takes an `(x, y, time)` tuple as parameter to
effectively display colors.

The purpose of the `Mapping` is to specify the current led layout. An `(x, y)`
position is assigned to each led. The `Animation` is then called on each of
those positions to determine the color that should be displayed on each led.

This is quite an efficient design, since the complexity of each animation is
directly linked to the number of leds: no useless computations are performed
for positions in space where there is no led. Moreover, `Animations` can be
reused on many system, without the need to implement it each time depending on
your current led layout.

# Led Strip

The simplest mapping is probably a simple led strip.

- `pixled::mapping::LedStrip(unsigned int length)`

#### Example

```cpp
pixled::mapping::LedStrip led_strip(20);
```
![LedStrip example](examples/led_strip/led_strip.png)

```cpp
#include "pixled.h"
#include "pixled/gif_output.h"

#define FPS 10

using namespace pixled;

int main(int argc, char** argv) {
		mapping::LedStrip led_strip(20);
		auto anim = hsb(RainbowWave(64, XLine(10), 20), 1., 1.);

		GifOutput gif_output(20*32, FIT_WIDTH, 32, FPS, led_panel);
		Runtime runtime(led_panel, gif_output, anim);
		gif_output.write(runtime, 20, "led_panel_rainbow.gif");
}
```
![LedStrip example](examples/led_strip/rainbow/rainbow_wave_x.gif)

# Led Panel

The other classical led mapping is the `LedPanel`:
- `pixled::mapping::LedPanel(unsigned int width, unsigned int height, PANEL_LINKING linking)`

The `linking` parameter defines how the panel is linked. 16 values are
available. Their names are in the from `A_B_C_D_FROM_E` where:
- `A_B` represents the direction of the first led row or column: `LEFT_RIGHT`,
  `RIGHT_LEFT`, `TOP_DOWN` or `DOWN_TOP`.
- `C_D` then defines how the second row or column is connected. Values are
  the same than for `A_B`.
- Finally, `E` defines from where the previously described scheme should begin: `BOTTOM`, `TOP`, `LEFT` or `RIGHT`.

Here is the possible values, with some schemes:

- `LEFT_RIGHT_LEFT_RIGHT_FROM_BOTTOM`
- `LEFT_RIGHT_LEFT_RIGHT_FROM_TOP`
- `LEFT_RIGHT_RIGHT_LEFT_FROM_BOTTOM`
- `LEFT_RIGHT_LEFT_RIGHT_FROM_TOP`
- `RIGHT_LEFT_RIGHT_LEFT_FROM_BOTTOM`
- `RIGHT_LEFT_RIGHT_LEFT_FROM_TOP`
- `RIGHT_LEFT_LEFT_RIGHT_FROM_BOTTOM`
- `RIGHT_LEFT_LEFT_RIGHT_FROM_TOP`
- `TOP_DOWN_TOP_DOWN_FROM_LEFT`
- `TOP_DOWN_TOP_DOWN_FROM_RIGHT`
- `TOP_DOWN_DOWN_TOP_FROM_LEFT`
- `TOP_DOWN_DOWN_TOP_FROM_RIGHT`
- `DOWN_TOP_DOWN_TOP_FROM_LEFT`
- `DOWN_TOP_DOWN_TOP_FROM_RIGHT`
- `DOWN_TOP_TOP_DOWN_FROM_LEFT`
- `DOWN_TOP_TOP_DOWN_FROM_RIGHT`


#### Examples

| Linking | Scheme |
|---------|--------|
| LEFT_RIGHT_RIGHT_LEFT_FROM_BOTTOM | ![LRLRB](examples/panel/LRLRB_.png) |
| `LEFT_RIGHT_LEFT_RIGHT_FROM_TOP` | ![LRLRT](examples/panel/LRLRT_.png) |
| `LEFT_RIGHT_RIGHT_LEFT_FROM_BOTTOM` | ![LRRLB](examples/panel/LRRLB_.png) |
| `TOP_DOWN_TOP_DOWN_FROM_LEFT` | ![TDTDL](examples/panel/TDTDL_.png) |
| `DOWN_TOP_TOP_DOWN_FROM_RIGHT` | ![DTTDR](examples/panel/DTTDR_.png) |

# Generic Mapping
## led

Leds in `pixled` are represented using the `pixled::led` class. `leds` are
associated to an `(x, y)` position in space, and to an `index`, that correspond
to the led position on the led strip. Currently, `pixled` only support
architectures based on a single led strip, i.e. where a single data output is
used.

A `led` in `pixled` can be instantiated using the following constructor:

- `pixled::led(point location, unsigned int index)`


## Mapping

The `pixled::Mapping` class allows to define led layouts using the most generic
API, on which the `TurtleMapping`, `LedStrip` and `LedPanel` are based.

A `Mapping` can be instantiated using the default constructor:
- `pixled::Mapping()`

`leds` can then simply be added to the `Mapping` using the following method:
- `pixled::Mapping::push(led led)`

And that's all! The `Mapping` can then be used to display any animation.

#### Example

The following example builds a `Mapping` representing a spirale shaped led
strip:
```cpp
using namespace pixled;

Mapping spirale_mapping() {
	// A generic Mapping
	Mapping mapping;
	// A spirale object such that r = a + b * theta, centered on (0, 0)
	spirale s(1, 0.01, {0, 0});

	// Builds 35 leds
	for(int i = 0; i < 35; i++) {
		// First angle at 90 degrees, then each 30 degrees
		point p = s(angle::fromDeg(90 + i * 30));
		// Adds a led to the mapping, at position p, index i on the led
		// strip
		mapping.push(led(p, i));
	}
}
```

The previous code defines the following led layout:
![Spirale led layout](examples/spirale/spirale.png)

Let's consider the following `Animation`, already presented on the `Animations`
section:
```cpp
using namespace pixled;

hsb rainbow_wave_x() {
	return hsb(
		RainbowWave(64, XLine(8), 20),
		1., 1.
	);
}
```
This `Animation` could be intuitively rendered on a 16x16 led panel:

```cpp
#define FPS 10

int main(int argc, char** argv) {
		pixled::mapping::LedPanel led_panel(
			16, 16, pixled::mapping::DOWN_TOP_DOWN_TOP_FROM_LEFT
			);
		auto anim = rainbow_wave_x();
		pixled::GifOutput gif_output(256, 256, FPS, led_panel);
		Runtime runtime(led_panel, gif_output, anim);
		gif_output.write(runtime, 20, "led_panel_rainbow.gif");
}
```
![RainbowWave X example](examples/rainbow/rainbow_wave_x.gif)

But since `Animation` design is independent from the led layout, the same
animation can trivially be applied to our spirale:

```cpp
#define FPS 10

int main(int argc, char** argv) {
		pixled::Mapping mapping = spirale_mapping();

		auto anim = rainbow_wave_x();
		pixled::GifOutput gif_output(256, 256, FPS, led_panel);
		Runtime runtime(mapping, gif_output, anim);
		gif_output.write(runtime, 20, "led_panel_rainbow.gif");
}
```
![RainbowWave X Spirale](examples/spirale/rainbow/rainbow_wave_x.gif)

Notice that the animation rendering is exactly the **same**! It has just been
automatically projected on a different led layout.
