# Animations

Animations in `Pixled` are built using functional programming concepts. This
allows to easily build complex and generic animations from only a few base
functions.

The main idea is that an `Animation` in `Pixled` is simply defined as a
function that returns a `Color` when called with spatial coordinates and the
current time as parameters.

This allows quite an efficient resource usage: indeed, a **single**
function is instantiated to describe a complete animation, independently of the
current led layout. It is then the purpose of the `Mapping` and the `Runtime`
to call the `Animation` function when required, only on points of the space
where leds are actually located.

Moreover, any `Animation` function can itself depend on user defined arguments,
that are themselves functions, what allows to easily build complex animation
scripts.

```cpp
// HSB color based Animation
auto anim = color::hsb(
		// Radial Rainbow hue
		RadialRainbowWave(
			// Spatial period
			32, 
			// Origin Point
			Point(
				// X = wave around x=8, amplitude 4, 25 frame period
				Wave<Coordinate>(25, 8, 4),
				// Y = 8
				8),
			// Rainbow time period
			50
			),
		// Saturation, Brightness
		1., 1.
		);
```
![Rainbow Introduction Example](examples/complex/moving_rainbow.gif)

The following tutorial will introduce function objects provided by `Pixled` and
example usages.

Examples are given on a 16x16 led matrix, but are completely independent from
the led layout (see [Mapping](Mapping) for more information).

# Table of Contents

- [Notations](#notations)
- [Time Parameter](#time-parameter)
- [color](#color)
  - [Basic Color usage](#basic-color-usage)
  - [Predefined colors](#predefined-colors)
- [animation](#animation)
  - [Rainbow](#rainbow)
  - [SinT](#sint)

# Notations

In order to simplify this tutorial, we will use the notation `return_type
some_function(->type x)` to specify that the function `some_function`
returns `return_type` instances, and takes as argument a **method** called `x`,
that must returns an instance of `type`. Functions can obviously take more
arguments, but the syntax is similar.

Notice that `Pixled` is smart enough to simplify functions definitions as much
as possible. Let's say that we have a function defined as `f(->int n)`. An
intance of `f` can be created in different ways:
- using an `int` constant:
  ```cpp
  auto fct = f(10)
  ```
  or
  ```cpp
  int n = 10;
  auto fct = f(n);
  ```
- using a predefined function, say `int g()`, that returns an int:
  ```cpp
  auto param = g();
  auto fct = f(param);
  ```
  Notice that, in this case, `param` can be safely reused as argument for other
  functions.

- Considering the same function `int g()`, `f` can also be initialized directly
  from a temporary value:
  ```cpp
  auto fct = f(g());
  ```

Even if the simplified notation is used to define functions, all the animation
examples given in sections below are written in **pure C++**, without any
syntax simplification.

# Time parameter

Many animations depends on a `Time` parameter. Currently, `Times` in `Pixled`
are defined in number of frames, so the actual time actually depends on the
`fps` value used when `Animations` are generated. This is not always
convenient, and is very likely to evolve in next releases, so that `Times` can
be specified in absolute values (as `s` or `ms` for example).

# Color
This section presents features defined in the `pixled::color` namespace.

## Basic Color Usage

Since `Animations` are functions that returns `Colors`, the simplest animation
that can possibly be defined is a static `Color`. `Colors` in Pixled can
currently be defined in three way:

- `pixled::Color pixled::color::rgb(->uint8 r, ->uint8 g, ->uint8 b)`
- `pixled::Color pixled::color::hsb(->float h, ->float s, ->float b)`
- predefined colors in namespace `pixled::color` (e.g.: `pixled::color::RED`)

HSB values are given with `h` in `[0, 360]`, `s` in `[0, 1]` and `b` in `[0, 1]`.

### Example

For a more visual aspect, the example uses `pixled::animation::Sequence`, that
will be explained later. For now, just consider that it sequentially displays
the three animations, for a duration of 10 frames each.

```cpp
auto anim = pixled::animation::Sequence({
		{pixled::color::rgb(200, 10, 10), 10},
		{pixled::color::hsb(250, .5, 1.), 10},
		{pixled::color::PINK, 10},
		});
```

![Color example](examples/color/color.gif)

## Predefined Colors

TODO

# Animation
This section presents features defined in the `pixled::animation` namespace.

## Rainbow :rainbow:

The previous examples defines `Colors` using colors using constant values.
However the power of `Pixled` is that each color component, `r`, `g`, `b`, `h`,
`s` or `b` can themselves be (potentially complex!) functions.

One of the simplest animation component available in `Pixled` is
`pixled::animation::Rainbow`. Its purpose is to generate a **hue** that varies
from `0` to `360` using a sinus wave with a given `period`.

- `float pixled::animation::Rainbow(-> Time period)`

### Example
```cpp
auto anim = pixled::color::hsb(
		// Rainbow hue
		pixled::animation::Rainbow(50),
		// Saturation
		1.,
		// Brightness
		1.
		);
```

![Rainbow Example 1](examples/animation/basic_rainbow_1.gif)

Defining a `Rainbow` as a **hue** (and not as a full `Color`) allows to easily
customize the **saturation** and **brightness** values of the `Rainbow`:
```cpp
auto anim = pixled::color::hsb(
		// Rainbow hue
		pixled::animation::Rainbow(50),
		// Saturation
		.8,
		// Brightness
		.5
		);
```

![Rainbow Example 2](examples/animation/basic_rainbow_2.gif)

Moreover, **brightness** and **saturation** values can themselves be functions,
as we'll see in the next example...

## SinT

The `SinT` method is a useful generic function that returns normalized values
(in `[0, 1]`) of a sinus with a given period. The `Rainbow` animation can
actually be directly generated using a `SinT`, since it is just a `SinT`
amplified with a factor `360.f`. We'll see how to build this later. For now,
here are some simple `SinT` example usages.

- `float pixled::animation::SinT(-> Time period)`

### Example

Makes **saturation** to oscillate between `0` and `1` with a period of `25`
frames:
```cpp
auto anim = pixled::color::hsb(100, pixled::animation::SinT(25), 1.);
```

![SinT Example](examples/sin_t/sin_t.gif)

Now that we have a few functions available, we can start to build interesting
things, for example to make the **brightness** of a `Rainbow` to oscillate
between `0` and `1` with a period of `25`:

```cpp
auto anim = pixled::color::hsb(
		// Rainbow hue (period of 50 frames)
		pixled::animation::Rainbow(50),
		// Saturation
		1.,
		// Sin brightness (period of 25 frames)
		pixled::animation::SinT(25)
		);
```

![Rainbow SinT](examples/sin_t/rainbow_sin_t.gif)
