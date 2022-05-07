To override different behaviors in the [SlashCommandService](../blob/master/Slqsh/SlashCommandService.cs), the process is quite simple:
1. Create your own SlashCommandService class and have it inherit from `SlashCommandService` (and implement the base constructor): 
```cs
public class ExampleSlashCommandService : SlashCommandService
{
    public ExampleSlashCommandService(IServiceProvider services, SlashCommandServiceConfiguration configuration, 
        DiscordClientBase client, ILogger<ExampleSlashCommandService> logger) 
        : base(services, configuration, client, logger)
    { }
}

```
2. Change your `AddSlqsh()` service collection call to its generic form, including your custom SlashCommandService type:
```cs
// inside ConfigureServices(), for example
services.AddSlqsh<ExampleSlashCommandService>();
```
3. Override the desired behavior via `override` methods in your custom SlashCommandService type. 

Available methods for overriding are:
| Method | Purpose |
| ------ | --- |
| `FilterModule` | Filters modules by type. Useful alongside a text command service for <br> filtering to only slash command modules. |
| `BuildModule` | Performs additional work on unbuilt internal modules before they are built. |
| `RegisterInternalCommandsAsync` | Registers internal Qmmands commands to be converted to slash commands.<br>Updates `RawCommands` and `Commands` properties. |
| `RegisterSlashCommandsAsync` | Converts registered Qmmands commands to slash commands, <br> then adds, updates, or deletes them via the client accordingly.<br>Accesses and writes to the configured `CommandDataFilePath` / `CommandDataFileName`. |
| `AddTypeParsersAsync` | Registers internal Qmmands type parsers for custom handling of parsed data.<br>Only needed if you plan to add additional type parsers.<br>Accesses the `Commands` property. |
| `HandleAutoCompleteAsync` | Used to handle auto complete interactions and dispatch them to auto-complete resolvers.<br>Would only recommend overriding if auto-complete behavior changes internally for Discord. |
| `HandleSlashCommandAsync` | Used to handle slash command interactions and converting them into handling code for Qmmands. <br>Accesses `RawCommands` and `Commands` properties. |
|` FormatFailureReason` | Converts failed command results into somewhat-helpful error messages. |

Any class which inherits from `SlashCommandService` can also set `RawCommands` and `Commands` directly, completely overriding their initial setup if desired for your nefarious purposes.