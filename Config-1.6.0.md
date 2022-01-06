### `token`

Tokens are used inside bot code to send commands back and forth to the API.

* Type: string

```yml
token: TOKEN
```


***


### `embedColor`

Used by some modules to set default embed color.

* Type: string
* Value: hex color

```yml
embedColor: '#19AFFF'
```


***


### `commandPrefix`

Command prefix for message commands

* Type: string

```yml
commandPrefix: '!'
```


***


### `owner`

Identify the bot owner.

* Type: string

```yml
owner: 'YourName'
```


***


### `guildId`

Set to register interaction commands to a specified guild only.

* Type: string, Object

```yml
guildId: 'guildIdHere'
```

```yml
guildId: ['guildIdHere1', 'guildIdHere2']
```


***


### `permissions`

Set permissions for commands.

#### `messageCommands`

Set permissions for message commands.

#### `enabled`

Toggle messageCommands permissions.

```yml
permissions:
  messageCommands:
    enabled: true
```

#### `commands`

Set of commands to set permissions for. See permissions list at [Discord Permission Flags](https://discord.js.org/#/docs/main/stable/class/Permissions?scrollTo=s-FLAGS).

* Type: Object[]

```yml
permissions:
  messageCommands:
    commands:
      - command: 'commandName'
        permissions: ['MANAGE_GUILD', 'BAN_MEMBERS']
      - command: 'commandName2'
        permissions: ['ADMINISTRATOR']
```

#### `interactionCommands`

Set permissions for message commands.

#### `enabled`

Toggle interactionCommands permissions.

```yml
permissions:
  interactionCommands:
    enabled: true
```

#### `commands`

Set of commands to set permissions for. See permissions list at [Discord Permission Flags](https://discord.js.org/#/docs/main/stable/class/Permissions?scrollTo=s-FLAGS).

* Type: Object[]

```yml
permissions:
  interactionCommands:
    commands:
      - command: 'commandName'
        permissions: ['MANAGE_GUILD', 'BAN_MEMBERS']
      - command: 'commandName2'
        permissions: ['ADMINISTRATOR']
```


***


### `blacklistChannels`

Ignore channels using their string id.

#### `enabled`

Enable blacklist channels

* Type: boolean

```yml
blacklistChannels:
  enabled: true
```

#### `channels`

List of channels to ignore.

* Type: object[]

```yml
blacklistChannels:
  enabled: true
  channels: ['channelIdHere']
```

#### `convertToWhitelist`

Convert blacklistChannels to whitelistChannels

* Type: boolean

```yml
blacklistChannels:
  enabled: true
  channels: ['channelIdHere']
  convertToWhitelist: true
```


***


### `processErrors`

Toggle if Axis will handle errors.

#### `clientShardError`

* Type: boolean

```yml
processErrors:
  clientShardError: true
```

#### `processWarning`

* Type: boolean

```yml
processErrors:
  processWarning: true
```

#### `processUnhandledRejection`

* Type: boolean

```yml
processErrors:
  processUnhandledRejection: false
```

#### `processUnhandledException`

* Type: boolean

```yml
processErrors:
  processUnhandledException: false
```


***


### `client`
Modify bot client options. view [Discord.js Client Options](https://discord.js.org/#/docs/main/stable/typedef/ClientOptions) to get the options.
* Type: object

* Type: object

```yml
client:
  intents: ['GUILDS','GUILD_MEMBERS','GUILD_INVITES','GUILD_VOICE_STATES','GUILD_MESSAGES','GUILD_MESSAGE_REACTIONS']
```


***



### `inviteFormat`

Bot invite URL format

* Type: string

```yml
inviteFormat: 'https://discord.com/oauth2/authorize?client_id=%id%&permissions=8&scope=bot%20applications.commands'
```


***


### `language`

Default language file path.

* Type: string

```yml
language: './config/language.yml'
```


***


### `version`

Compatible bot version **This is not recommended to modify its value**

* Type: string

```yml
value: '1.6.0'
```
