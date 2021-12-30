## 1.6.0 Config
## 1.5.2 Config
## 1.4.4 Config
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

* Type: string

```yml
guildId: 'guildIdHere'
```


***


### `pemissions`

Set permissions to a commands by grouping them.

#### `messageCommands`

Permissions for message commands.

##### `enabled`

Toggle message commands permissions

* Type: boolean

```yml
permissions:
  messageCommands:
    enabled: true
```

##### `adminOnlyCommands`

List all commands usable for users with `ADMINISTRATOR` permission

* Type: object[]

```yml
permissions:
  messageCommands:
    enabled: true
    adminOnlyCommands: ['command1', 'command2']
```

##### `moderatorOnlyCommands`

List all commands usable for users with `KICK_MEMBERS`,`BAN_MEMBERS` permissions

* Type: object[]

```yml
permissions:
  messageCommands:
    enabled: true
    moderatorOnlyCommands: ['command1', 'command2']
```

#### `interactionCommands`

Permissions for interaction commands (slash commands).

##### `enabled`

Toggle interaction commands permissions

* Type: boolean

```yml
permissions:
  interactionCommands:
    enabled: true
```

##### `adminOnlyCommands`

List all commands usable for users with `ADMINISTRATOR` permission

* Type: object[]

```yml
permissions:
  interactionCommands:
    enabled: true
    adminOnlyCommands: ['command1', 'command2']
```

##### `moderatorOnlyCommands`

List all commands usable for users with `KICK_MEMBERS`,`BAN_MEMBERS` permissions

* Type: object[]

```yml
permissions:
  interactionCommands:
    enabled: true
    moderatorOnlyCommands: ['command1', 'command2']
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


### `presence`

Set bot activity presence.

#### `enabled`

Toggle presence feature.

* Type: boolean

```yml
presence:
  enabled: true
```

#### `status`

Set bot status

* Type: string
* Values: `online`, `idle`, `dnd`, `offline`

```yml
presence:
  enabled: true
  status: 'online'
```

#### `type`

Set status type

* Type: string
* Values: `PLAYING`, `STREAMING`, `LISTENING`, `WATCHING`

```yml
presence:
  enabled: true
  status: 'online'
  type: 'PLAYING'
```

#### `activityName`

Set activity name

* Type: string

```yml
presence:
  enabled: true
  status: 'online'
  type: 'PLAYING'
  activityName: 'Minecraft'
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

### `inviteFormat`

Bot invite URL format

* Type: string

```yml
inviteFormat: 'https://discord.com/oauth2/authorize?client_id=%id%&permissions=8&scope=bot%20applications.commands'
```

### `language`

Default language file path.

* Type: string

```yml
language: './config/language.yml'
```

### `version`

Compatible bot version **This is not recommended to modify its value**

* Type: string

```yml
value: '1.4.4'
```
