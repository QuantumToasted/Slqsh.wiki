(In case this page fails to get updated, refer to [this file](../blob/master/Slqsh/Extensions/CommandExtensions.cs) for an up-to-date (albeit in code) list.)

This is the default list of supported parameter/option types for commands. It can be expanded or modified via the [SlashCommandServiceConfiguration](../blob/master/Slqsh/SlashCommandServiceConfiguration.cs).

## Disqord types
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

## CLR types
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