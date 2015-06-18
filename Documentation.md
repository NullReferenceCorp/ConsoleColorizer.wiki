<?xml version="1.0" encoding="UTF-16"?>

#NRC.ConsoleColorizer

##ConsoleColorizer.ColoredConsole
            


            A drop-in static replacement for 
  *See: T:System.Console*
's write methods.
            


            

***Example:***
            



You can use via 

````

ColoredConsole.Write()

````






            or
            





***Example:***

````

using Console=NRC.ConsoleColorizer.ColoredConsole;

````






            
        

###Methods
   
    

####
        


                Sets console color configuration and executions an action.
            



#####Parameters
          

***colorArgument: ***
                The color configuration for the 
  *See: T:System.Console*
 to use while executing the code
                block.
            



***action: ***The action to execute.



#####Example
          

***Example:***
                

````


                    ColoredConsoleWrapper.Write(new ConsoleColorArgument(ConsoleColor.Blue), () =&gt; Console.WriteLine("hi in blue"));
                    ColoredConsoleWrapper.Write(new ConsoleColorArgument(ConsoleColor.Blue, ConsoleColor.DarkGreen), () =&gt; Console.WriteLine("hi in blue on GREEN!"));
              

````


            

####
        


                Sets console color configuration and executions an action asynchronously.
            



#####Parameters
          

***colorArgument: ***
                The color configuration for the 
  *See: T:System.Console*
 to use while executing the code
                block.
            



***action: ***The action to execute.



#####Example
          

***Example:***
                

````


               async () =&gt; await ColoredConsoleWrapper.WriteAsync(
                 new ConsoleColorArgument(ConsoleColor.Blue, ConsoleColor.DarkGreen),
                  async () =&gt;
                 {
                    Console.Write("I am pausing for 3 seconds...");
                    await Task.Delay(TimeSpan.FromSeconds(3)); //Simulate Blocking
                    Console.WriteLine("Done.");
                    ColoredConsole.WriteLine("I can even nest this!", ConsoleColor.DarkRed, ConsoleColor.Gray);
                    Console.WriteLine("Back to original color configuration!");
                 })
              

````


            

##ConsoleColorizer.ColoredConsoleWrapper
            


                This is a wrapper that allows you to set 
  *See: T:System.Console*
 output colors via
                
  *See: T:NRC.ConsoleColorizer.ConsoleColorArgument*
 and execute an arbitrary code block.
            


        

###Methods
   
    

####
        Write(NRC.ConsoleColorizer.ConsoleColorArgument,System.Action)


                Sets console color configuration and executions an action.
            



#####Parameters
          

***colorArgument: ***
                The color configuration for the 
  *See: T:System.Console*
 to use while executing the code
                block.
            



***action: ***The action to execute.



#####Example
          

***Example:***
                

````


                    ColoredConsoleWrapper.Write(new ConsoleColorArgument(ConsoleColor.Blue), () =&gt; Console.WriteLine("hi in blue"));
                    ColoredConsoleWrapper.Write(new ConsoleColorArgument(ConsoleColor.Blue, ConsoleColor.DarkGreen), () =&gt; Console.WriteLine("hi in blue on GREEN!"));
              

````


            

####
        Write(NRC.ConsoleColorizer.ConsoleColorArgument,System.Func{System.Threading.Tasks.Task})


                Sets console color configuration and executions an action asynchronously.
            



#####Parameters
          

***colorArgument: ***
                The color configuration for the 
  *See: T:System.Console*
 to use while executing the code
                block.
            



***action: ***The action to execute.



#####Example
          

***Example:***
                

````


               async () =&gt; await ColoredConsoleWrapper.WriteAsync(
                 new ConsoleColorArgument(ConsoleColor.Blue, ConsoleColor.DarkGreen),
                  async () =&gt;
                 {
                    Console.Write("I am pausing for 3 seconds...");
                    await Task.Delay(TimeSpan.FromSeconds(3)); //Simulate Blocking
                    Console.WriteLine("Done.");
                    ColoredConsole.WriteLine("I can even nest this!", ConsoleColor.DarkRed, ConsoleColor.Gray);
                    Console.WriteLine("Back to original color configuration!");
                 })
              

````


            

##ConsoleColorizer.ConsoleColorArgument
            


                This class holds 
  *See: T:System.Console*
 color configuration.
            


        

###Properties

      
        ####ForegroundColor
            


                This is the 
  *See: T:System.ConsoleColor*
 that is to be mapped to 
  *See: P:System.Console.ForegroundColor*

            


        
        ####BackgroundColor
            


                This is the 
  *See: T:System.ConsoleColor*
 that is to be mapped to 
  *See: P:System.Console.BackgroundColor*

            


        

###Methods
   
    

####
        
            Constructor: 
            ConsoleColorizer.ConsoleColorArgument(System.Nullable{System.ConsoleColor},System.Nullable{System.ConsoleColor})


                This constructor allows you to set both the 
  *See: P:System.Console.ForegroundColor*
 and
                
  *See: P:System.Console.BackgroundColor*
 of the function call.
            



#####Parameters
          

***foregroundColor: ***
                This is the 
  *See: T:System.ConsoleColor*
 that is to be mapped to 
  *See: P:System.Console.ForegroundColor*

                




                    If this parameter is  null, it is ignored and nothing is set.
                




            



***backgroundColor: ***
                This is the 
  *See: T:System.ConsoleColor*
 that is to be mapped to 
  *See: P:System.Console.BackgroundColor*

                




                    If this parameter is  null, it is ignored and nothing is set.
                




            



##ConsoleColorizer.DynamicConsoleColorizer
            


                DynamicConsoleColorizer is a proxy for System.Console that looks for color commands in the form of a
                
  *See: T:NRC.ConsoleColorizer.ConsoleColorArgument*
 argument
                that can be located in any argument position.
            


            

***Example:***
                This sample shows how to use the 
  *See: T:NRC.ConsoleColorizer.DynamicConsoleColorizer*

                

````

 
                    var console = new DynamicConsoleColorizer();
                    dynamicConsole.WriteLine("Hey there, I am the default.");
                    dynamicConsole.WriteLine(new ConsoleColorArgument(ConsoleColor.Blue), "HI BLUE");
                    dynamicConsole.Write(new ConsoleColorArgument(ConsoleColor.Red, ConsoleColor.DarkGreen), "Hi I'm Red on a Dark Green Background");
                    dynamicConsole.Write("I'm Normal. and on the same line.");
                    dynamicConsole.WriteLine(new ConsoleColorArgument(ConsoleColor.DarkYellow, ConsoleColor.Cyan), "I'm not normal!!");
            

````


            
        

##ConsoleColorizer.ConsoleHelper
            


                This class is used to swap out and preserve the existing 
  *See: P:System.Console.ForegroundColor*
 and
                
  *See: P:System.Console.BackgroundColor*
 of the console.
            


        