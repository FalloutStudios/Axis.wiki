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