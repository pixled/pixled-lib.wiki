# Geometry

The `pixled::geometry` namespace contains functions that can be used to work
with spatial coordinates. They are notably used to define functions that return
`points` and `lines`, that are themselves used for various purpose, such as
specifying the origin of a `RainbowWave` or `RadialRainbowWave`.

# Table of Contents

- [X Y](#x-y)
- [Point](#point)
- [Angle](#angle)
- [Line](#line)
  - [XLine](#xline)
  - [YLine](#yline)
  - [AlphaLine](#alphaline)
  

## X Y
Functions that returns the current X / Y coordinates are defined as follow:
- `float pixled::geometry::X()`
- `float pixled::geometry::Y()`

As a reminder, a `pixled` function is _evaluated_ at any time `t` on any point
`p`. In consequence, the `X()`/`Y()` functions respectively return `p.x` and
`p.y` for any time `t`.

### Example

```cpp
using namespace pixled;

rgb x() {
	return rgb(Cast<std::uint8_t>(10*X()), 0, 0);
}
```
![Pixled X example](examples/geometry/x.gif)

```cpp
using namespace pixled;

rgb y() {
	return rgb(Cast<std::uint8_t>(10*Y()), 0, 0);
}
```
![Pixled Y example](examples/geometry/y.gif)

> #### Note
> `10*X()` and `10*Y()` return `float` values, but `rgb` components are
> represented as `std::uint8_t`, so it is (currently) required to use
> `Cast<std::uint8_t>(...)` for the color component to be valid.

## Point
### Base
The `Point` function is defined as follow:
- `pixled::point pixled::geometry::Point(->float x, ->float y)`

> #### Note
> `pixled::point` designates a **scalar type**, while `pixled::geometry::Point`
> is a **function** that returns `pixled::point` instances. When using the
> `pixled` namespace, be careful to not confuse those types (`point` vs
> `Point`). However, when building animations, you are more likely to use the
> `Point` function, that is capitalized, as any other `pixled` function.

### Distance

The euclidian distance between two points can be defined as follow:
- `float pixled::geometry::Distance(-> point p1, -> point p2)`

### Example

```cpp
using namespace pixled;

rgb point() {
	return rgb(
		Cast<std::uint8_t>(10*Distance(Point(0, 0), Point(X(), Y()))),
		0,
		0
	);
```
![Pixled Point Example](examples/geometry/point.gif)

Never forget that in `pixled`, any parameter can also be a function.
```cpp
using namespace pixled;

rgb moving_point() {
	return rgb(
		Cast<std::uint8_t>(10*Distance(Point(16*SinT(2*FPS), 8), Point(X(), Y()))),
		Cast<std::uint8_t>(100*SinT(FPS)),
		50
	);
}
```
![Pixled Moving Point Example](examples/geometry/moving_point.gif)

## Angle

`Angles` can be defined in degree or in radian:
- `pixled::angle pixled::geometry::AngleDeg(-> float degree)`
- `pixled::angle pixled::geometry::AngleRad(-> float radian)`

The `float pixled::PI` constant can also be used to easily specify angles in
radian.

## Line

### Base
The `Line` function is defined as follow:
- `pixled::line pixled::geometry::Line(->float a, ->float b, ->float c)`

This defines the `line` that is the solution of the equation `a*x + b*y + c =
0`.
So, for example, `Line(-1, 0, 0)` defines the line `y=x`.

`pixled` also provides other functions that can be used to define `lines` more
intuitively.

### Distance
The euclidian distance from a `Point` to a `Line` is defined as follow:
- `float pixled::geometry::LineDistance(-> line l, -> point p)`

#### Example

```cpp
using namespace pixled;

rgb line() {
	return rgb(
		Cast<std::uint8_t>(20*LineDistance(Line(1, -1, 0), Point(X(), Y()))),
		0,
		0
	);
}
```
![Pixled Line Example](examples/geometry/line.gif)


### XLine

Defines an vertical line such as `x=c`:

- `pixled::line pixled::geometry::XLine(->float c)`

#### Example

```cpp
using namespace pixled;

rgb x_line() {
	return rgb(
		0,
		Cast<std::uint8_t>(20*LineDistance(XLine(8), Point(X(), Y()))),
		0
	);
}
```
![Pixled XLine example](examples/geometry/x_line.gif)

```cpp
using namespace pixled;

rgb moving_x_line() {
	return rgb(
		0,
		Cast<std::uint8_t>(20*LineDistance(
			XLine(8 + 8*(SinT(FPS)-0.5f)), Point(X(), Y())
		)),
		0
	);
}
```
![Pixled Moving XLine example](examples/geometry/moving_x_line.gif)

### YLine

Defines an horizontal line such as `y=c`:

- `pixled::line pixled::geometry::YLine(->float c)`

#### Example

```cpp
using namespace pixled;

rgb y_line() {
	return rgb(
		0,
		0,
		Cast<std::uint8_t>(20*LineDistance(YLine(8), Point(X(), Y())))
		);
}
```
![Pixled YLine example](examples/geometry/y_line.gif)

```cpp
using namespace pixled;

rgb moving_y_line() {
	return rgb(
		0,
		0,
		Cast<std::uint8_t>(20*LineDistance(
			YLine(8 + 8*(SinT(FPS)-0.5f)), Point(X(), Y())
		))
	);
}
```
![Pixled Moving YLine example](examples/geometry/moving_y_line.gif)


### AlphaLine

Defines a line that goes through the specified `point`, making the specified
`angle` with the horizontal axis.

- `pixled::line pixled::geometry::AlphaLine(-> pixled::point p, -> pixled::angle alpha)`

#### Example

```cpp
using namespace pixled;

rgb alpha_line() {
	return rgb(
		0,
		0,
		Cast<std::uint8_t>(20*LineDistance(
			AlphaLine(Point(0, 0), AngleRad(PI/4)),
			Point(X(), Y())
		))
	);
}
```
![Pixled AlphaLine example](examples/geometry/alpha_line.gif)

```cpp
using namespace pixled;

rgb moving_alpha_line() {
	return rgb(
		60,
		0,
		Cast<std::uint8_t>(10*LineDistance(
			AlphaLine(Point(6, 6), AngleRad(
				PI*T()/FPS
			)),
			Point(X(), Y())
		))
	);
}
```
![Pixled Moving AlphaLine example](examples/geometry/moving_alpha_line.gif)

# RAINBOOOOWWWWW :rainbow:
```cpp
hsb insane_rainbow() {
	auto waving_x = Wave<coordinate>(50, 8, 8);
	return hsb(
		// hue
		RainbowWave(
			// Spatial period
			64,
			// Origin line
			AlphaLine(
				// Dynamic line point (middle)
				Point(waving_x, 8),
				// Dynamic angle
				AngleDeg(360.f * T() / 50.f)
			),
			25
		),
		// saturation, brightness
		1., 1.
	);
}
```
![RAINBOOOOWWWWW](examples/rainbow/insane_rainbow.gif)

See [Animations](Animations) for more geometric based animations, such as
`RainbowWave` or `RadialRainbowWave`.
