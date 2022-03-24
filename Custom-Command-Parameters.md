# Default Parameter Types
This is the default list of supported parameter/option types for commands. It can be expanded or modified via the [SlashCommandServiceConfiguration](../blob/master/Slqsh/SlashCommandServiceConfiguration.cs).

### Disqord types
<details>
  <summary>Click to expand</summary>

| Parameter type | Equivalent option type |
| -------------- | ----------- |
| `IRole` | `SlashCommandOptionType.Role` |
| `IUser` | `SlashCommandOptionType.User` |
| `IMember` | `SlashCommandOptionType.User` |
| `IGuildChannel` | `SlashCommandOptionType.Channel` |
| `ITextChannel` | `SlashCommandOptionType.Channel` |
| `IVoiceChannel` | `SlashCommandOptionType.Channel` |
| `ICategoryChannel` | `SlashCommandOptionType.Channel` |
| `IThreadChannel` | `SlashCommandOptionType.Channel` |
| `IMentionableEntity` | `SlashCommandOptionType.Mentionable` |
| `IAttachment` | `SlashCommandOptionType.Attachment` |
</details>

### CLR types
<details>
  <summary>Click to expand</summary>

| Parameter type | Equivalent option type |
| -------------- | ----------- |
| `string` | `SlashCommandOptionType.String` |
| `bool` | `SlashCommandOptionType.Boolean` |
| `bool?` | `SlashCommandOptionType.Boolean` |
| `int` | `SlashCommandOptionType.Integer` |
| `uint` | `SlashCommandOptionType.Integer` |
| `byte` | `SlashCommandOptionType.Integer` |
| `sbyte` | `SlashCommandOptionType.Integer` |
| `short` | `SlashCommandOptionType.Integer` |
| `ushort` | `SlashCommandOptionType.Integer` |
| `int?` | `SlashCommandOptionType.Integer` |
| `uint?` | `SlashCommandOptionType.Integer` |
| `byte?` | `SlashCommandOptionType.Integer` |
| `sbyte?` | `SlashCommandOptionType.Integer` |
| `short?` | `SlashCommandOptionType.Integer` |
| `ushort?` | `SlashCommandOptionType.Integer` |
| `decimal` | `SlashCommandOptionType.Number` |
| `double` | `SlashCommandOptionType.Number` |
| `decimal?` | `SlashCommandOptionType.Number` |
| `double?` | `SlashCommandOptionType.Number` |
</details>

# Custom type parsing
At the moment, adding custom types via TypeParsers is supported, albeit a little wonky in implementation. The steps are simple:
1. Create your own custom TypeParser implementation, inheriting from either `SlashCommandTypeParser<T>` or `SlashGuildCommandTypeParser<T>`, implementing its `ParseAsync` method.
2. Override `AddTypeParsersAsync()`, adding your TypeParser (See [[Overriding SlashCommandService Behavior|Overriding SlashCommandService Behavior]]).
```cs
public override ValueTask AddTypeParsersAsync()
{
    Commands.AddTypeParser(new MyCustomTypeParser());
    return base.AddTypeParsersAsync();
}
```
3. In any command where you wish to use this custom type as a parameter, simply decorate your parameter with `[ParseFromString]`.
```cs
[Command("custom")]
[Description("Test your new custom type!")]
public SlashCommandResult Custom(
    [ParseFromString]
    [Description("A string representing the custom type.")]
        MyCustomType customType)
{ ... }
```