_Note: First letter in lowercase is used to indicate instance._

## `Coords`

Coords is basic coordinates struct with `x` and `y` ints.

It can be initialized from `(int, int)` [`Tuple`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-tuples), and it is recommended to create `Coords` that way.

## `Color`

`Color` is a 24-bit (3 bytes) color.

You can convert bytes to normalized (0-1) floats by using `color.Normal`.

This struct supports basic overlay effects, such as addition, subtraction and multiplication.

Gradients can be created by using `Color.Gradient()`.