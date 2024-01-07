By default, there is only 16 `ConsoleColors` that can be displayed. UltraConsole implements it's own `Color` struct, that allows you to display 24 bit RGB colors with [ANSI Escape Sequences](https://en.wikipedia.org/wiki/ANSI_escape_code).

To quickly write colored text, you can pass in `Color` as the second argument of `Write`/`WriteLine` method

```cs
Console.WriteLine("Hello World!", new Color(128, 0, 255));
```

![Writing color to console](https://cdn.discordapp.com/attachments/716958123482415166/1193412586658598912/image.png?ex=65ac9f15&is=659a2a15&hm=e72873df97cd729ed1b1fa6526a29840d5dcbba662fcfb2f8376980318ca1dc3&)

ANSI Sequences also can be used to have some text effects. (most of which are not supported though)

```cs
Console.WriteLine("Hello World!", GraphicsMode.Underline);
```

![Underlining text](https://cdn.discordapp.com/attachments/716958123482415166/1193412606887735356/image.png?ex=65ac9f1a&is=659a2a1a&hm=592b68a7b82f3040991eabf640daf94b77886944e628e2bf98039c38caaf74c8&)

## `GraphicEffect`

To fully control everything, foreground, background and text effect, `GraphicEffect` struct is used.

```cs
GraphicEffect graphic = new(
    new(255, 0, 0),
    new(128, 0, 0),
    GraphicsMode.Underline);

Console.WriteLine("Hello World!", graphic);

```

![Using GraphicEffect](https://cdn.discordapp.com/attachments/716958123482415166/1193413811152113744/image.png?ex=65aca039&is=659a2b39&hm=87028c966b76c6049ec31a77b150590f28501420d023332ba3546d04b2fd64c7&)

## `FormatString`

To have more complicated coloring, you need to use `FormatString`. It's basically a string with an array of `GraphicEffect?`s for each character.

To create `FormatString`, you need to use `FormatString.Create()`. This code creates green `Hello World!` string.

```cs
FormatString.Create("Hello World!", new Color(0, 255, 0));
```

When writing `FormatString` to the console, the color and the effect (from now on referred to as "graphic") don't change when the `GraphicEffect?` is null. This means, that `GraphicEffect?`s don't just indicate the graphic of a single character, but instead represent a start of region with specific graphic.

Here's example to demonstrate that:

```cs
Color?[] colors = new Color?[]
{
    null,
    new(0, 0, 255),
    null,
    null,
    new(255, 0, 255)
};

FormatString text = FormatString.Create("Lorem ipsum", colors);

Console.WriteLine(text);
```

![FormatString example](https://cdn.discordapp.com/attachments/716958123482415166/1193420150762918049/image.png?ex=65aca620&is=659a3120&hm=07e498f51ccb75367b817481094db797268ce50c5cb6c4fe2e487018419d8fca&)

You can use that for color effects:

```cs
Color?[] colors = new Color?[text.Length];

for (int i = 0; i < text.Length; i++)
{
    colors[i] = new(0, 0, (byte)(90 + i * 10));
}

Console.WriteLine(FormatString.Create(text, colors));
```

![Creating blue gradient with loop](https://cdn.discordapp.com/attachments/716958123482415166/1193422749616582776/image.png?ex=65aca88c&is=659a338c&hm=e967f0e124587ffe76d8fd88ca7d27631d5f46f571315f0367d2943462096dd9&)
