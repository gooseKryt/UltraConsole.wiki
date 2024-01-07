UltraConsole uses it's own implementation of `UConsole` class, replacing `System.Console`, so it is recommended to do one of these things:

```cs
using Console = UltraConsole.UConsole;
```
```cs
using static UltraConsole.UConsole;
```

It is recommended to use the second option if you're using `UConsole` class very frequently in your code.

UltraConsole controls windows console on the low levels, so to start writing code you need to call the `Init()` method at the start of your app.

![Init parameters](https://media.discordapp.net/attachments/716958123482415166/1193402563454832650/image.png?ex=65ac95bf&is=659a20bf&hm=6b4e29bb0397429c099c10c70d6748d1ae7b0c6bb82cb15934da8d61e63a8042&=&format=webp&quality=lossless&width=1439&height=34)

You can change each parameter individually, to change console settings.

---

Normally windows console contains two separate entities: window and buffer, where buffer is a big sheet of text, and window is a literal window, through which you see parts of buffer. This is logical for writing commands in console, because you can see long history of commands. However, it is not helpful for making games and other apps in console.

In UltraConsole, window and buffer are the same, and there is no scrolling through buffer. Every character is displayed somewhere on a screen.

### Example app

```cs
using Console = UltraConsole.UConsole;

namespace ExampleApp;

internal class Program
{
    private static void Main()
    {
        Console.Init(
            title: "",
            size: (64, 18));

        Console.WriteLine("Hello World!");

        Console.ReadKey();
    }
}
```

![Result of running the app](https://cdn.discordapp.com/attachments/716958123482415166/1193405097875619840/image.png?ex=65ac981b&is=659a231b&hm=07a0c856b3d19047c1cbd82beaf9222baae20d7fa9b344ef688590e58bd786e0&)

As you can see, window is handled and controlled by UltraConsole, you cant scroll or change size. This ensures that your app displays the way it should be.

**Next: [Colors and effects](https://github.com/gooseKryt/UltraConsole/wiki/Colors-and-effects)**

## Troubleshooting

**CA1416**: This call site is reachable on all platforms. 'Method' is only supported on: 'Windows' 7.0 and later.

![Compiler error screenshot](https://media.discordapp.net/attachments/716958123482415166/1193400364792299583/image.png?ex=65ac93b3&is=659a1eb3&hm=69a0bd46b680a58d23726f4b8d308cc0faebdd4568463e959af914102a6da556&=&format=webp&quality=lossless&width=675&height=191)

**Fix**: UltraConsole library is made for Windows, while .NET is cross-platform. To fix this, go to Project properties -> Application -> Target OS and set to Windows.

![Setting target OS to Windows](https://media.discordapp.net/attachments/716958123482415166/1193401850385408101/image.png?ex=65ac9515&is=659a2015&hm=2611521537d4b95ca3ecef1ed3b8d348c65340be1560b8d886d58fd1297aa792&=&format=webp&quality=lossless&width=405&height=139)