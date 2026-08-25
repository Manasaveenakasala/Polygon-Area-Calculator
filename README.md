# Polygon Area Calculator

A lightweight Python module for working with rectangles and squares. It can calculate a shape's area, perimeter, and diagonal, render a small ASCII picture, and determine how many smaller rectangles fit inside a larger one.

## Project structure

```
Polygon Area/
└── polygon_area_calculator
```

The source file is intentionally a library module: running it directly does not print anything. Import its classes into your own Python script to use it.

## Requirements

- Python 3
- No third-party packages

## Usage

Because the source file has no `.py` extension, load it by path with `runpy`:

```python
import runpy

shapes = runpy.run_path("Polygon Area/polygon_area_calculator")
Rectangle = shapes["Rectangle"]
Square = shapes["Square"]

rect = Rectangle(10, 5)
print(rect.get_area())       # 50
print(rect.get_perimeter())  # 30
print(rect.get_diagonal())   # 11.180339887498949
print(rect)                  # Rectangle(width=10, height=5)
```

### Rectangle

```python
rect = Rectangle(6, 4)

rect.set_width(8)
rect.set_height(3)

print(rect.get_area())
print(rect.get_perimeter())
print(rect.get_diagonal())
print(rect.get_picture())
```

`get_picture()` returns a rectangle made from `*` characters. Pictures larger than 50 units wide or high return `"Too big for picture."` instead.

### Square

`Square` inherits from `Rectangle` and keeps its width and height equal whenever its size is changed.

```python
square = Square(5)
square.set_side(4)
square.set_width(6)  # Both width and height become 6

print(square.get_area())  # 36
print(square)             # Square(side=6)
```

### Fitting shapes

Use `get_amount_inside()` to find how many whole copies of a rectangle fit into another rectangle without rotation.

```python
container = Rectangle(20, 10)
tile = Rectangle(4, 2)

print(container.get_amount_inside(tile))  # 25
```

The method uses whole-number division, so partial shapes are not counted.

## API reference

| Class | Method | Description |
| --- | --- | --- |
| `Rectangle(width, height)` | `set_width(width)` | Updates the width. |
|  | `set_height(height)` | Updates the height. |
|  | `get_area()` | Returns `width × height`. |
|  | `get_perimeter()` | Returns `2 × (width + height)`. |
|  | `get_diagonal()` | Returns the diagonal length. |
|  | `get_picture()` | Returns an ASCII representation, up to 50 × 50. |
|  | `get_amount_inside(shape)` | Returns the number of unrotated whole shapes that fit. |
| `Square(side)` | `set_side(side)` | Updates both dimensions. |
|  | `set_width(side)` / `set_height(side)` | Updates both dimensions to preserve square geometry. |
