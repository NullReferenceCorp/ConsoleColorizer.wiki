# NRC.ConsoleColorizer

## ConsoleColorizer.ColoredConsole

A drop-in static replacement for `System.Console`'s write methods.

***Example:***

You can use via 

````csharp
ColoredConsole.Write()
````

or

***Example:***

````csharp
using Console=NRC.ConsoleColorizer.ColoredConsole;
````

### Methods
#### NRC.ConsoleColorizer.ColoredConsoleWrapper.Write(NRC.ConsoleColorizer.ConsoleColorArgument,System.Action)
Sets console color configuration and executions an action.
##### Parameters

| Name | Description |
| ---- | ----------- |
| ***colorArgument***| The color configuration for the `System.Console` to use while executing the code block. |
| ***action*** | The action to execute. |

##### Example

***Example:***
````csharp
ColoredConsoleWrapper.Write(new ConsoleColorArgument(ConsoleColor.Blue), () => Console.WriteLine("hi in blue"));
ColoredConsoleWrapper.Write(new ConsoleColorArgument(ConsoleColor.Blue, ConsoleColor.DarkGreen), () => Console.WriteLine("hi in blue on GREEN!"));
````
#### NRC.ConsoleColorizer.ColoredConsoleWrapper.Write(NRC.ConsoleColorizer.ConsoleColorArgument,System.Func{System.Threading.Tasks.Task})
Sets console color configuration and executions an action asynchronously.
##### Parameters

| Name | Description |
| ---- | ----------- |
| ***colorArgument*** | The color configuration for the `System.Console` to use while executing the code block. |
| ***action*** | The action to execute. |
 
##### Example


***Example:***

````csharp
async () => await ColoredConsoleWrapper.WriteAsync(
    new ConsoleColorArgument(ConsoleColor.Blue, ConsoleColor.DarkGreen),
    async () =>
    {
        Console.Write("I am pausing for 3 seconds...");
        await Task.Delay(TimeSpan.FromSeconds(3)); //Simulate Blocking
        Console.WriteLine("Done.");
        ColoredConsole.WriteLine("I can even nest this!", ConsoleColor.DarkRed, ConsoleColor.Gray);
        Console.WriteLine("Back to original color configuration!");
    })
````

## ConsoleColorizer.ColoredConsoleWrapper


This is a wrapper that allows you to set `System.Console` output colors via
`NRC.ConsoleColorizer.ConsoleColorArgument` and execute an arbitrary code block.

### Methods

#### Write(NRC.ConsoleColorizer.ConsoleColorArgument,System.Action)

Sets console color configuration and executions an action.

##### Parameters

| Name | Description |
| ---- | ----------- |
| ***colorArgument*** | The color configuration for the `System.Console` to use while executing the code block. |
| ***action*** | The action to execute. |

##### Example

***Example:***

````csharp
ColoredConsoleWrapper.Write(new ConsoleColorArgument(ConsoleColor.Blue), () => Console.WriteLine("hi in blue"));
ColoredConsoleWrapper.Write(new ConsoleColorArgument(ConsoleColor.Blue, ConsoleColor.DarkGreen), () => Console.WriteLine("hi in blue on GREEN!"));
````
#### Write(NRC.ConsoleColorizer.ConsoleColorArgument,System.Func{System.Threading.Tasks.Task})

Sets console color configuration and executions an action asynchronously.
##### Parameters

| Name | Description |
| ---- | ----------- |
| ***colorArgument*** | The color configuration for the `System.Console` to use while executing the code block. |
| ***action*** | The action to execute. |

##### Example

***Example:***

````csharp
async () => await ColoredConsoleWrapper.WriteAsync(
    new ConsoleColorArgument(ConsoleColor.Blue, ConsoleColor.DarkGreen),
    async () =>
    {
        Console.Write("I am pausing for 3 seconds...");
        await Task.Delay(TimeSpan.FromSeconds(3)); //Simulate Blocking
        Console.WriteLine("Done.");
        ColoredConsole.WriteLine("I can even nest this!", ConsoleColor.DarkRed, ConsoleColor.Gray);
        Console.WriteLine("Back to original color configuration!");
    }) 
````

## ConsoleColorizer.ConsoleColorArgument

This class holds `System.Console` color configuration.

### Properties

#### ForegroundColor

This is the `System.ConsoleColor` that is to be mapped to `System.Console.ForegroundColor`

#### BackgroundColor

This is the `System.ConsoleColor` that is to be mapped to `System.Console.BackgroundColor`

### Methods

#### Constructor: ConsoleColorizer.ConsoleColorArgument(System.Nullable{System.ConsoleColor},System.Nullable{System.ConsoleColor})


This constructor allows you to set both the `System.Console.ForegroundColor` and
`System.Console.BackgroundColor` of the function call.
##### Parameters

| Name | Description |
| ---- | ----------- |
| ***foregroundColor*** |This is the `System.ConsoleColor` that is to be mapped to System.Console.ForegroundColor` If this parameter is  null, it is ignored and nothing is set.|
| ***backgroundColor*** | This is the `System.ConsoleColor` that is to be mapped to `System.Console.BackgroundColor`. If this parameter is  null, it is ignored and nothing is set.|

## ConsoleColorizer.DynamicConsoleColorizer

DynamicConsoleColorizer is a proxy for System.Console that looks for color commands in the form of a
`NRC.ConsoleColorizer.ConsoleColorArgument` argument
that can be located in any argument position.


***Example:***
This sample shows how to use the `NRC.ConsoleColorizer.DynamicConsoleColorizer`

````csharp
var console = new DynamicConsoleColorizer();
dynamicConsole.WriteLine("Hey there, I am the default.");
dynamicConsole.WriteLine(new ConsoleColorArgument(ConsoleColor.Blue), "HI BLUE");
dynamicConsole.Write(new ConsoleColorArgument(ConsoleColor.Red, ConsoleColor.DarkGreen), "Hi I'm Red on a Dark Green Background");
dynamicConsole.Write("I'm Normal. and on the same line.");
dynamicConsole.WriteLine(new ConsoleColorArgument(ConsoleColor.DarkYellow, ConsoleColor.Cyan), "I'm not normal!!");
````

## ConsoleColorizer.ConsoleHelper

This class is used to swap out and preserve the existing `System.Console.ForegroundColor` and
`System.Console.BackgroundColor` of the console.