
# NRC.ConsoleColorizer


## <a name="T:NRC.ConsoleColorizer.ColoredConsole">ColoredConsole</a>

A drop-in static replacement for 's write methods.


#### Example

You can use via ColoredConsole.Write() or using Console=NRC.ConsoleColorizer.ColoredConsole;


## <a name="T:NRC.ConsoleColorizer.ColoredConsoleWrapper">ColoredConsoleWrapper</a>

This is a wrapper that allows you to set output colors via and execute an arbitrary code block.


### <a name="M:NRC.ConsoleColorizer.ColoredConsoleWrapper.Write(colorArgument, action)">Write(colorArgument, action)</a>

Sets console color configuration and executions an action.

| Name | Description |
| ---- | ----------- |
| colorArgument | *NRC.ConsoleColorizer.ConsoleColorArgument*<br> The color configuration for the to use while executing the code block.  |
| action | *System.Action*<br>The action to execute. |


#### Example

 ColoredConsoleWrapper.Write(new ConsoleColorArgument(ConsoleColor.Blue), () => Console.WriteLine("hi in blue")); ColoredConsoleWrapper.Write(new ConsoleColorArgument(ConsoleColor.Blue, ConsoleColor.DarkGreen), () => Console.WriteLine("hi in blue on GREEN!")); 


### <a name="M:NRC.ConsoleColorizer.ColoredConsoleWrapper.Write(colorArgument, action)">Write(colorArgument, action)</a>

Sets console color configuration and executions an action asynchronously.

| Name | Description |
| ---- | ----------- |
| colorArgument | *NRC.ConsoleColorizer.ConsoleColorArgument*<br> The color configuration for the to use while executing the code block.  |
| action | *System.Func{System.Threading.Tasks.Task}*<br>The action to execute. |


#### Example

 async () => await ColoredConsoleWrapper.WriteAsync( new ConsoleColorArgument(ConsoleColor.Blue, ConsoleColor.DarkGreen), async () => { Console.Write("I am pausing for 3 seconds..."); await Task.Delay(TimeSpan.FromSeconds(3)); //Simulate Blocking Console.WriteLine("Done."); ColoredConsole.WriteLine("I can even nest this!", ConsoleColor.DarkRed, ConsoleColor.Gray); Console.WriteLine("Back to original color configuration!"); }) 


## <a name="T:NRC.ConsoleColorizer.ConsoleColorArgument">ConsoleColorArgument</a>

This class holds color configuration.


### <a name="M:NRC.ConsoleColorizer.ConsoleColorArgument.#ctor(foregroundColor, backgroundColor)">Constructor(foregroundColor, backgroundColor)</a>

This constructor allows you to set both the and of the function call.

| Name | Description |
| ---- | ----------- |
| foregroundColor | *System.Nullable{System.ConsoleColor}*<br> This is the that is to be mapped to If this parameter is null, it is ignored and nothing is set.  |
| backgroundColor | *System.Nullable{System.ConsoleColor}*<br> This is the that is to be mapped to If this parameter is null, it is ignored and nothing is set.  |

### <a name="P:NRC.ConsoleColorizer.ConsoleColorArgument.BackgroundColor">BackgroundColor</a>

This is the that is to be mapped to


### <a name="P:NRC.ConsoleColorizer.ConsoleColorArgument.ForegroundColor">ForegroundColor</a>

This is the that is to be mapped to


## <a name="T:NRC.ConsoleColorizer.ConsoleHelper">ConsoleHelper</a>

This class is used to swap out and preserve the existing and of the console.


## <a name="T:NRC.ConsoleColorizer.DynamicConsoleColorizer">DynamicConsoleColorizer</a>

DynamicConsoleColorizer is a proxy for System.Console that looks for color commands in the form of a argument that can be located in any argument position.


#### Example

 This sample shows how to use the var console = new DynamicConsoleColorizer(); dynamicConsole.WriteLine("Hey there, I am the default."); dynamicConsole.WriteLine(new ConsoleColorArgument(ConsoleColor.Blue), "HI BLUE"); dynamicConsole.Write(new ConsoleColorArgument(ConsoleColor.Red, ConsoleColor.DarkGreen), "Hi I'm Red on a Dark Green Background"); dynamicConsole.Write("I'm Normal. and on the same line."); dynamicConsole.WriteLine(new ConsoleColorArgument(ConsoleColor.DarkYellow, ConsoleColor.Cyan), "I'm not normal!!"); 


