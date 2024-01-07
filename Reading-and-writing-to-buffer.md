## `WriteAt()`

You can write individual characters to buffer by using `WriteAt()` method.

By default it wont move cursor after writing. If you add `bool` argument, it will either make cursor stay at character, or return to it's original position.

```cs
Console.WriteAt("A", (3, 5), false);
```

![Write at](https://cdn.discordapp.com/attachments/716958123482415166/1193427637805269053/image.png?ex=65acad19&is=659a3819&hm=36a7dbd18403b4c4b8cafbdc75f9434abe2b752630c85e691ae41de9f4fe76df&)

The `returnCursor` is false, so it stays at the location of written character.

## Reading buffer

Sometimes you need to know what characters are currently in the buffer. You can do this by using `ReadBuffer()`, it takes a segment of buffer and gives it to you.

To just read one line you can use `ReadBufferLine()`, and `ReadBufferChar()` for one char.

```cs
Console.Write(
    "qazwsxe\n" +
    "dcrfvtgbyh\n" +
    "nu\n" +
    "jmikolp\n\n");

Console.WriteLine(Console.ReadBufferLine((1, 0), 3));
// Expected output: "azw"
Console.WriteLine(Console.ReadBufferChar((3, 3)));
// Expected output: 'k'
```

![Reading from buffer](https://cdn.discordapp.com/attachments/716958123482415166/1193430298537508944/image.png?ex=65acaf94&is=659a3a94&hm=0f530e2eafb6df5286749de69e4003b58124f11ba74caa9d17fce440cbad1edc&)

## `GraphicOverride()`

`GraphicOverride()` and `ColorOverride()` methods change how a character in console looks without changing what character it is.

```cs
Console.Write(
    "qazwsxe\n" +
    "dcrfvtgbyh\n" +
    "nu\n" +
    "jmikolp\n\n");

Console.ColorOverride(new(0, 128, 255), (1, 1));
```

![Overriding color](https://cdn.discordapp.com/attachments/716958123482415166/1193433260383027300/image.png?ex=65acb256&is=659a3d56&hm=df4cfa1716179680c3045f4a7530b096f73b6fee6187bff054c7568643698d3a&)