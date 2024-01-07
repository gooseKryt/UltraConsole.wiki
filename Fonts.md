You can change text font and size by using `Font` and `SetFont()`.

```cs
Console.SetFont(Font.Cascadia_Code, 32);
```

![Changing font](https://cdn.discordapp.com/attachments/716958123482415166/1193435705427378226/image.png?ex=65acb49d&is=659a3f9d&hm=483507fa2512a34c84beae287545138165f2687d5b84a92ef8f71e9fc1a088d3&)

You can also set font in `Init()`.

```cs
Console.Init(
    font: Font.Cascadia_Code,
    fontSize: 32);
```

Windows console also can have "Vector" font, which has separate width and height.

```cs
Console.SetFont(Font.Vector(36, 16));
```

![Vector font](https://cdn.discordapp.com/attachments/716958123482415166/1193436730305560696/image.png?ex=65acb591&is=659a4091&hm=f5734b2b9f5cafecb1b91aea3ea56e43e96220d2b4943aac2747436a7722dff5&)

Vector font has it's size inside of the struct, so `SetFont()` ignores the `size` argument when `font` is vector.