When a chat message starts with the '!' character, it will be parsed as a ToolkitChatCommand.

## Creating A New Commmand

In your mod, if you haven't already, create a new Folder called Defs. Create a new xml file for commands. The ToolkitCore by default stores its command definitions under Defs/Commands/Commands.xml.

As an example, ToolkitCore provides a !hello command which outputs "Hello World"  into the chat. It can only be used by broadcasters for testing purposes. You can use this as a base for writing  your new command.

```
<Defs>
  <ToolkitCore.Models.ToolkitChatCommand>
    <defName>HelloWorld</defName>
    <commandText>hello</commandText>
    <enabled>true</enabled>
    <commandClass>ToolkitCore.CommandMethods.HelloWorld</commandClass>
    <requiresMod>false</requiresMod>
    <requiresBroadcaster>true</requiresBroadcaster>
  </ToolkitCore.Models.ToolkitChatCommand>
</Defs>
```

## Command Methods

Now that we've defined our command, lets make it do something. ToolkitCore provides an abstract object called ToolkitCore.Models.CommandMethod. Here is the class from the HelloWorld command.

```
namespace ToolkitCore.CommandMethods
{
    public class HelloWorld : CommandMethod
    {
        public HelloWorld(ITwitchCommand twitchCommand) : base(twitchCommand)
        {
            
        }

        // You can omit this method, it does not need to be overridden. If you do however, make sure to keep the base method  to check for viewer privileges  
        public override bool CanExecute(ITwitchCommand twitchCommand)
        {
            if (!base.CanExecute(twitchCommand)) return false;

            return true;
        }

        public override void Execute(ITwitchCommand twitchCommand)
        {
            TwitchWrapper.SendChatMessage("Hello World!");
        }
    }
}
```

In your xml definition for the command, make sure to update the commandClass to not use the HelloWorld example. Remember to include your namespace.

> <commandClass>**ToolkitCore.CommandMethods.** HelloWorld</commandClass>

## TwitchLib.Client.Models.ChatCommand

If you need to further parse the command, you should check properties in the [ChatCommand](https://swiftyspiffy.com/TwitchLib/Client/class_twitch_lib_1_1_client_1_1_models_1_1_chat_command.html) and [ChatMessage](https://swiftyspiffy.com/TwitchLib/Client/class_twitch_lib_1_1_client_1_1_models_1_1_chat_message.html) objects.