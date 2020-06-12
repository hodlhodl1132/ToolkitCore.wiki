<a name='assembly'></a>
# ToolkitCore (In Progress)

## Contents

- [AddonMenu](#T-ToolkitCore-AddonMenu 'ToolkitCore.AddonMenu')
  - [ToolkitCore#Interfaces#IAddonMenu#MenuOptions()](#M-ToolkitCore-AddonMenu-ToolkitCore#Interfaces#IAddonMenu#MenuOptions 'ToolkitCore.AddonMenu.ToolkitCore#Interfaces#IAddonMenu#MenuOptions')
- [ChatCommandEvent](#T-ToolkitCore-Models-Mixer-ChatCommandEvent 'ToolkitCore.Models.Mixer.ChatCommandEvent')
  - [Command()](#M-ToolkitCore-Models-Mixer-ChatCommandEvent-Command 'ToolkitCore.Models.Mixer.ChatCommandEvent.Command')
  - [Parameters()](#M-ToolkitCore-Models-Mixer-ChatCommandEvent-Parameters 'ToolkitCore.Models.Mixer.ChatCommandEvent.Parameters')
- [ChatMessageEvent](#T-ToolkitCore-Models-Mixer-ChatMessageEvent 'ToolkitCore.Models.Mixer.ChatMessageEvent')
  - [IsBroadcaster()](#M-ToolkitCore-Models-Mixer-ChatMessageEvent-IsBroadcaster 'ToolkitCore.Models.Mixer.ChatMessageEvent.IsBroadcaster')
  - [IsModerator()](#M-ToolkitCore-Models-Mixer-ChatMessageEvent-IsModerator 'ToolkitCore.Models.Mixer.ChatMessageEvent.IsModerator')
  - [Message()](#M-ToolkitCore-Models-Mixer-ChatMessageEvent-Message 'ToolkitCore.Models.Mixer.ChatMessageEvent.Message')
  - [Service()](#M-ToolkitCore-Models-Mixer-ChatMessageEvent-Service 'ToolkitCore.Models.Mixer.ChatMessageEvent.Service')
  - [UserId()](#M-ToolkitCore-Models-Mixer-ChatMessageEvent-UserId 'ToolkitCore.Models.Mixer.ChatMessageEvent.UserId')
  - [Username()](#M-ToolkitCore-Models-Mixer-ChatMessageEvent-Username 'ToolkitCore.Models.Mixer.ChatMessageEvent.Username')
  - [Whisper()](#M-ToolkitCore-Models-Mixer-ChatMessageEvent-Whisper 'ToolkitCore.Models.Mixer.ChatMessageEvent.Whisper')
- [CommandInterfaceBase](#T-ToolkitCore-CommandInterfaceBase 'ToolkitCore.CommandInterfaceBase')
  - [ParseCommand(command)](#M-ToolkitCore-CommandInterfaceBase-ParseCommand-ToolkitCore-Interfaces-ICommand- 'ToolkitCore.CommandInterfaceBase.ParseCommand(ToolkitCore.Interfaces.ICommand)')
- [CommandMethod](#T-ToolkitCore-Models-CommandMethod 'ToolkitCore.Models.CommandMethod')
  - [#ctor(toolkitChatCommand,command)](#M-ToolkitCore-Models-CommandMethod-#ctor-ToolkitCore-Models-ToolkitChatCommand,ToolkitCore-Interfaces-ICommand- 'ToolkitCore.Models.CommandMethod.#ctor(ToolkitCore.Models.ToolkitChatCommand,ToolkitCore.Interfaces.ICommand)')
  - [Command](#F-ToolkitCore-Models-CommandMethod-Command 'ToolkitCore.Models.CommandMethod.Command')
  - [ToolkitChatCommand](#F-ToolkitCore-Models-CommandMethod-ToolkitChatCommand 'ToolkitCore.Models.CommandMethod.ToolkitChatCommand')
  - [CanExecute()](#M-ToolkitCore-Models-CommandMethod-CanExecute 'ToolkitCore.Models.CommandMethod.CanExecute')
  - [Execute()](#M-ToolkitCore-Models-CommandMethod-Execute 'ToolkitCore.Models.CommandMethod.Execute')
- [DatabaseController](#T-ToolkitCore-Database-DatabaseController 'ToolkitCore.Database.DatabaseController')
  - [LoadObject\`\`1(fileName,mod,obj)](#M-ToolkitCore-Database-DatabaseController-LoadObject``1-System-String,Verse-Mod,``0@- 'ToolkitCore.Database.DatabaseController.LoadObject``1(System.String,Verse.Mod,``0@)')
  - [LoadToolkit()](#M-ToolkitCore-Database-DatabaseController-LoadToolkit 'ToolkitCore.Database.DatabaseController.LoadToolkit')
  - [SaveObject(obj,fileName,mod)](#M-ToolkitCore-Database-DatabaseController-SaveObject-System-Object,System-String,Verse-Mod- 'ToolkitCore.Database.DatabaseController.SaveObject(System.Object,System.String,Verse.Mod)')
  - [SaveToolkit()](#M-ToolkitCore-Database-DatabaseController-SaveToolkit 'ToolkitCore.Database.DatabaseController.SaveToolkit')
- [HelloWorld](#T-ToolkitCore-CommandMethods-HelloWorld 'ToolkitCore.CommandMethods.HelloWorld')
  - [#ctor(toolkitChatCommand,command)](#M-ToolkitCore-CommandMethods-HelloWorld-#ctor-ToolkitCore-Models-ToolkitChatCommand,ToolkitCore-Interfaces-ICommand- 'ToolkitCore.CommandMethods.HelloWorld.#ctor(ToolkitCore.Models.ToolkitChatCommand,ToolkitCore.Interfaces.ICommand)')
  - [CanExecute()](#M-ToolkitCore-CommandMethods-HelloWorld-CanExecute 'ToolkitCore.CommandMethods.HelloWorld.CanExecute')
  - [Execute()](#M-ToolkitCore-CommandMethods-HelloWorld-Execute 'ToolkitCore.CommandMethods.HelloWorld.Execute')
- [IAddonMenu](#T-ToolkitCore-Interfaces-IAddonMenu 'ToolkitCore.Interfaces.IAddonMenu')
  - [MenuOptions()](#M-ToolkitCore-Interfaces-IAddonMenu-MenuOptions 'ToolkitCore.Interfaces.IAddonMenu.MenuOptions')
- [ICommand](#T-ToolkitCore-Interfaces-ICommand 'ToolkitCore.Interfaces.ICommand')
  - [Command()](#M-ToolkitCore-Interfaces-ICommand-Command 'ToolkitCore.Interfaces.ICommand.Command')
  - [Parameters()](#M-ToolkitCore-Interfaces-ICommand-Parameters 'ToolkitCore.Interfaces.ICommand.Parameters')
- [IMessage](#T-ToolkitCore-Interfaces-IMessage 'ToolkitCore.Interfaces.IMessage')
  - [IsBroadcaster()](#M-ToolkitCore-Interfaces-IMessage-IsBroadcaster 'ToolkitCore.Interfaces.IMessage.IsBroadcaster')
  - [IsModerator()](#M-ToolkitCore-Interfaces-IMessage-IsModerator 'ToolkitCore.Interfaces.IMessage.IsModerator')
  - [Message()](#M-ToolkitCore-Interfaces-IMessage-Message 'ToolkitCore.Interfaces.IMessage.Message')
  - [Service()](#M-ToolkitCore-Interfaces-IMessage-Service 'ToolkitCore.Interfaces.IMessage.Service')
  - [UserId()](#M-ToolkitCore-Interfaces-IMessage-UserId 'ToolkitCore.Interfaces.IMessage.UserId')
  - [Username()](#M-ToolkitCore-Interfaces-IMessage-Username 'ToolkitCore.Interfaces.IMessage.Username')
  - [Whisper()](#M-ToolkitCore-Interfaces-IMessage-Whisper 'ToolkitCore.Interfaces.IMessage.Whisper')
- [MessageInterfaceBase](#T-ToolkitCore-MessageInterfaceBase 'ToolkitCore.MessageInterfaceBase')
  - [ParseMessage(message)](#M-ToolkitCore-MessageInterfaceBase-ParseMessage-ToolkitCore-Interfaces-IMessage- 'ToolkitCore.MessageInterfaceBase.ParseMessage(ToolkitCore.Interfaces.IMessage)')
- [ViewerController](#T-ToolkitCore-Controllers-ViewerController 'ToolkitCore.Controllers.ViewerController')
  - [CreateViewer(service,username,userId)](#M-ToolkitCore-Controllers-ViewerController-CreateViewer-ToolkitCore-Models-Services-Service,System-String,System-Int32- 'ToolkitCore.Controllers.ViewerController.CreateViewer(ToolkitCore.Models.Services.Service,System.String,System.Int32)')
  - [GetViewer(service,username)](#M-ToolkitCore-Controllers-ViewerController-GetViewer-ToolkitCore-Models-Services-Service,System-String- 'ToolkitCore.Controllers.ViewerController.GetViewer(ToolkitCore.Models.Services.Service,System.String)')
  - [ViewerExists(service,username)](#M-ToolkitCore-Controllers-ViewerController-ViewerExists-ToolkitCore-Models-Services-Service,System-String- 'ToolkitCore.Controllers.ViewerController.ViewerExists(ToolkitCore.Models.Services.Service,System.String)')

<a name='T-ToolkitCore-AddonMenu'></a>
## AddonMenu `type`

##### Namespace

ToolkitCore

##### Summary

The Main ToolkitCore AddonMenu

<a name='M-ToolkitCore-AddonMenu-ToolkitCore#Interfaces#IAddonMenu#MenuOptions'></a>
### ToolkitCore#Interfaces#IAddonMenu#MenuOptions() `method`

##### Summary

Generates a list of FloatMenuOptions for quick access to ToolkitCore windows/functions

##### Returns

A list of FloatMenuOptions

##### Parameters

This method has no parameters.

<a name='T-ToolkitCore-Models-Mixer-ChatCommandEvent'></a>
## ChatCommandEvent `type`

##### Namespace

ToolkitCore.Models.Mixer

##### Summary

Main class for implementing ICommand Interface for Mixer Chat Commands

<a name='M-ToolkitCore-Models-Mixer-ChatCommandEvent-Command'></a>
### Command() `method`

##### Summary

Method for getting the first string of the message without the prefixed exclamation point

##### Returns

First string of the command

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Models-Mixer-ChatCommandEvent-Parameters'></a>
### Parameters() `method`

##### Summary

Method for getting the message as a list of strings separated by spaces

##### Returns

List of strings from command

##### Parameters

This method has no parameters.

<a name='T-ToolkitCore-Models-Mixer-ChatMessageEvent'></a>
## ChatMessageEvent `type`

##### Namespace

ToolkitCore.Models.Mixer

##### Summary

Main class for implementing IMessage Interface for Mixer Chat Messages

<a name='M-ToolkitCore-Models-Mixer-ChatMessageEvent-IsBroadcaster'></a>
### IsBroadcaster() `method`

##### Summary

Method for retrieving whether user who send the message is the broadcaster of the channel the message originated from

##### Returns

Broadcaster Bool

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Models-Mixer-ChatMessageEvent-IsModerator'></a>
### IsModerator() `method`

##### Summary

Method for retreiving whether user who sent the message is a moderator of the channel the message originated from

##### Returns

Moderator Bool

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Models-Mixer-ChatMessageEvent-Message'></a>
### Message() `method`

##### Summary

Method for retrieving raw text from message

##### Returns

Message String

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Models-Mixer-ChatMessageEvent-Service'></a>
### Service() `method`

##### Summary

Method for retrieving which service the message originated from

##### Returns

Service Enum

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Models-Mixer-ChatMessageEvent-UserId'></a>
### UserId() `method`

##### Summary

Method for retrieving unique numerical identfier of user who sent the message

##### Returns

Userid Integer

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Models-Mixer-ChatMessageEvent-Username'></a>
### Username() `method`

##### Summary

Method for retrieving username of the user who sent the message

##### Returns

Username String

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Models-Mixer-ChatMessageEvent-Whisper'></a>
### Whisper() `method`

##### Summary

Method for retrieving whether the message was a whisper

##### Returns

Whisper Bool

##### Parameters

This method has no parameters.

<a name='T-ToolkitCore-CommandInterfaceBase'></a>
## CommandInterfaceBase `type`

##### Namespace

ToolkitCore

##### Summary

An abstract class for receiving Commands through ToolkitCores Connections

<a name='M-ToolkitCore-CommandInterfaceBase-ParseCommand-ToolkitCore-Interfaces-ICommand-'></a>
### ParseCommand(command) `method`

##### Summary

An abstract method for recieving commands which includes info related to that command

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [ToolkitCore.Interfaces.ICommand](#T-ToolkitCore-Interfaces-ICommand 'ToolkitCore.Interfaces.ICommand') | An interface with methods from chat commands |

<a name='T-ToolkitCore-Models-CommandMethod'></a>
## CommandMethod `type`

##### Namespace

ToolkitCore.Models

##### Summary

The CommandMethod class
Contains methods for checking if a command can execute and what should happen upon execution

<a name='M-ToolkitCore-Models-CommandMethod-#ctor-ToolkitCore-Models-ToolkitChatCommand,ToolkitCore-Interfaces-ICommand-'></a>
### #ctor(toolkitChatCommand,command) `constructor`

##### Summary

Constructor for a CommandMethod

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| toolkitChatCommand | [ToolkitCore.Models.ToolkitChatCommand](#T-ToolkitCore-Models-ToolkitChatCommand 'ToolkitCore.Models.ToolkitChatCommand') | Def Object that contains properties related to command execution |
| command | [ToolkitCore.Interfaces.ICommand](#T-ToolkitCore-Interfaces-ICommand 'ToolkitCore.Interfaces.ICommand') | Interface that contains methods for getting properties from a chat message |

<a name='F-ToolkitCore-Models-CommandMethod-Command'></a>
### Command `constants`

##### Summary

Interface that contains methods for getting properties from a chat message

<a name='F-ToolkitCore-Models-CommandMethod-ToolkitChatCommand'></a>
### ToolkitChatCommand `constants`

##### Summary

Def Object that contains properties related to command execution

<a name='M-ToolkitCore-Models-CommandMethod-CanExecute'></a>
### CanExecute() `method`

##### Summary

Checks if command is enabled and viewer attempting execution of command has correct role

##### Returns

A bool of whether viewer is allowed to execute CommandMethod

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Models-CommandMethod-Execute'></a>
### Execute() `method`

##### Summary

What should happen when the CommandMethod executes

##### Parameters

This method has no parameters.

<a name='T-ToolkitCore-Database-DatabaseController'></a>
## DatabaseController `type`

##### Namespace

ToolkitCore.Database

##### Summary

Main class for saving and loading data related to ToolkitCore and addons

<a name='M-ToolkitCore-Database-DatabaseController-LoadObject``1-System-String,Verse-Mod,``0@-'></a>
### LoadObject\`\`1(fileName,mod,obj) `method`

##### Summary

Method to deserialize and return an objecct from a json file, Uses mod name to load from unique namespace for files

##### Returns

A bool that indicates whether or not file was found from parameters

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the file you wish to load from |
| mod | [Verse.Mod](#T-Verse-Mod 'Verse.Mod') | The mod that you are loading from |
| obj | [\`\`0@](#T-``0@ '``0@') | Out parameter for refering the deserialized object, object is null if loading file fails |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | Type of Object to deserialize from |

<a name='M-ToolkitCore-Database-DatabaseController-LoadToolkit'></a>
### LoadToolkit() `method`

##### Summary

Method that runs during loading of Rimworld saves

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Database-DatabaseController-SaveObject-System-Object,System-String,Verse-Mod-'></a>
### SaveObject(obj,fileName,mod) `method`

##### Summary

Method to serialize and save an object into a Json file, Uses mod name to create unique namespaces for files

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object you wish to serialize |
| fileName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the file you wish to save to |
| mod | [Verse.Mod](#T-Verse-Mod 'Verse.Mod') | The mod that you are saving from |

<a name='M-ToolkitCore-Database-DatabaseController-SaveToolkit'></a>
### SaveToolkit() `method`

##### Summary

Method that runs during saving of Rimworld Files

##### Parameters

This method has no parameters.

<a name='T-ToolkitCore-CommandMethods-HelloWorld'></a>
## HelloWorld `type`

##### Namespace

ToolkitCore.CommandMethods

##### Summary

An example CommandMethodObject

<a name='M-ToolkitCore-CommandMethods-HelloWorld-#ctor-ToolkitCore-Models-ToolkitChatCommand,ToolkitCore-Interfaces-ICommand-'></a>
### #ctor(toolkitChatCommand,command) `constructor`

##### Summary

Constructor of CommandMethod that assigns the ToolkitChatCommand that matches the Command() string

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| toolkitChatCommand | [ToolkitCore.Models.ToolkitChatCommand](#T-ToolkitCore-Models-ToolkitChatCommand 'ToolkitCore.Models.ToolkitChatCommand') | A Def Object that contains properties related to command Execution |
| command | [ToolkitCore.Interfaces.ICommand](#T-ToolkitCore-Interfaces-ICommand 'ToolkitCore.Interfaces.ICommand') | Interface that contains methods for getting properties from a chat message |

<a name='M-ToolkitCore-CommandMethods-HelloWorld-CanExecute'></a>
### CanExecute() `method`

##### Summary

Whether or not the command may execute

##### Returns

A bool that decides if the command will execute

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-CommandMethods-HelloWorld-Execute'></a>
### Execute() `method`

##### Summary

What should happen when the CommandMethod executes

##### Parameters

This method has no parameters.

<a name='T-ToolkitCore-Interfaces-IAddonMenu'></a>
## IAddonMenu `type`

##### Namespace

ToolkitCore.Interfaces

##### Summary

Main interface for creating an AddonMenu Def

<a name='M-ToolkitCore-Interfaces-IAddonMenu-MenuOptions'></a>
### MenuOptions() `method`

##### Summary

Method for creating list of MenuOptions

##### Returns

list of FloatMenuOptions

##### Parameters

This method has no parameters.

<a name='T-ToolkitCore-Interfaces-ICommand'></a>
## ICommand `type`

##### Namespace

ToolkitCore.Interfaces

##### Summary

Inteface containing properties related to commands sent from chat

<a name='M-ToolkitCore-Interfaces-ICommand-Command'></a>
### Command() `method`

##### Summary

Method for retrieving the first parameter of text from chat message

##### Returns

First string from chat message without the prefixed exclamation point

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Interfaces-ICommand-Parameters'></a>
### Parameters() `method`

##### Summary

Chat message separated into list of strings separated by spaces

##### Returns

List of strings of the message

##### Parameters

This method has no parameters.

<a name='T-ToolkitCore-Interfaces-IMessage'></a>
## IMessage `type`

##### Namespace

ToolkitCore.Interfaces

##### Summary

Inteface containing properties related to messages sent from chat

<a name='M-ToolkitCore-Interfaces-IMessage-IsBroadcaster'></a>
### IsBroadcaster() `method`

##### Summary

Method for retrieving whether or not the user who sent the message is the Broadcaster of the channel the message originated from

##### Returns

A bool of whether the User is the Broadcaster

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Interfaces-IMessage-IsModerator'></a>
### IsModerator() `method`

##### Summary

Method for retrieving whether or not the user who sent the message is a Moderator of the channel the message originated from

##### Returns

A bool of whether the User is a Moderator

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Interfaces-IMessage-Message'></a>
### Message() `method`

##### Summary

Method for retrieving the raw text sent from a message

##### Returns

String containing chat message

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Interfaces-IMessage-Service'></a>
### Service() `method`

##### Summary

Method for retrieving the Streaming Service the message originated from

##### Returns

Service Enum for different Streaming Platforms

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Interfaces-IMessage-UserId'></a>
### UserId() `method`

##### Summary

Method for retrieving the Unique userid from the streaming platform the message originated from

##### Returns

Unique Integer Identfier for the User that send the message

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Interfaces-IMessage-Username'></a>
### Username() `method`

##### Summary

Method for retrieving the username the message originated from

##### Returns

String containing username

##### Parameters

This method has no parameters.

<a name='M-ToolkitCore-Interfaces-IMessage-Whisper'></a>
### Whisper() `method`

##### Summary

Method for retrieving whether or not the message was sent as a whisper

##### Returns

A bool of whether the message whas a whisper

##### Parameters

This method has no parameters.

<a name='T-ToolkitCore-MessageInterfaceBase'></a>
## MessageInterfaceBase `type`

##### Namespace

ToolkitCore

##### Summary

An abstract class for receiving Messages through ToolkitCores Connections

<a name='M-ToolkitCore-MessageInterfaceBase-ParseMessage-ToolkitCore-Interfaces-IMessage-'></a>
### ParseMessage(message) `method`

##### Summary

An abstract method for recieving messages which includes info related to that messages

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [ToolkitCore.Interfaces.IMessage](#T-ToolkitCore-Interfaces-IMessage 'ToolkitCore.Interfaces.IMessage') | An interface with methods from chat messages |

<a name='T-ToolkitCore-Controllers-ViewerController'></a>
## ViewerController `type`

##### Namespace

ToolkitCore.Controllers

##### Summary

Main class for Getting, Checking Existance, and Creating Viewers

<a name='M-ToolkitCore-Controllers-ViewerController-CreateViewer-ToolkitCore-Models-Services-Service,System-String,System-Int32-'></a>
### CreateViewer(service,username,userId) `method`

##### Summary

Method to create a new viewer if they don't exist already

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| service | [ToolkitCore.Models.Services.Service](#T-ToolkitCore-Models-Services-Service 'ToolkitCore.Models.Services.Service') | Enum for different streaming platforms |
| username | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | String of the username of the new Viewer |
| userId | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Int numerical id of viewer that comes from the streaming platform |

<a name='M-ToolkitCore-Controllers-ViewerController-GetViewer-ToolkitCore-Models-Services-Service,System-String-'></a>
### GetViewer(service,username) `method`

##### Summary

If exists get a viewer that matches service and username parameters

##### Returns

Viewer object that contains properties from viewer

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| service | [ToolkitCore.Models.Services.Service](#T-ToolkitCore-Models-Services-Service 'ToolkitCore.Models.Services.Service') | Enum for different streaming platforms |
| username | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | String of the username of requested viewer |

<a name='M-ToolkitCore-Controllers-ViewerController-ViewerExists-ToolkitCore-Models-Services-Service,System-String-'></a>
### ViewerExists(service,username) `method`

##### Summary

Method to check if viewer previously exists

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| service | [ToolkitCore.Models.Services.Service](#T-ToolkitCore-Models-Services-Service 'ToolkitCore.Models.Services.Service') | Enum for different streaming platforms |
| username | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | String of the username of the requested viewer |
