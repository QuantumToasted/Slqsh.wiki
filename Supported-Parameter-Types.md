(In case this page fails to get updated, refer to [this file](../blob/master/Slqsh/Extensions/CommandExtensions.cs) for an up-to-date (albeit in code) list.)

This is the default list of supported parameter/option types for commands. It can be expanded or modified via the [SlashCommandServiceConfiguration](../blob/master/Slqsh/SlashCommandServiceConfiguration.cs).

| Parameter type | Option type |
| -------------- | ----------- |
| `string` | `SlashCommandOptionType.String` |
| `IRole` | `SlashCommandOptionType.Role` |
| `IUser` | `SlashCommandOptionType.User` |
| `IMember` | `SlashCommandOptionType.User` |
| `IGuildChannel` | `SlashCommandOptionType.Channel` |
| `ITextChannel` | `SlashCommandOptionType.Channel` |
| `IVoiceChannel` | `SlashCommandOptionType.Channel` |
| `ICategoryChannel` | `SlashCommandOptionType.Channel` |
| `IThreadChannel` | `SlashCommandOptionType.Channel` |
| `bool` | `SlashCommandOptionType.Boolean` |
| `bool?` | `SlashCommandOptionType.Boolean` |
| `IMentionableEntity` | `SlashCommandOptionType.Mentionable` |
| `IAttachment` | `SlashCommandOptionType.Attachment` |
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