# Modules

Modules are scripts that are loaded after the bot has been connected and also can contain commands or custom actions.

# Naming modules

The name of the modules is changed into lower case letters and must not contain any numerals or special characters. Module names are formed by separating the file name by a dot and using the first word as the module name. Modules that begin with an underscore will be ignored.

## Names example

### Normal module name

```
Example.js
```

```
Module: example
```

### With dot module

```
example.author.js
```

```
Module: example
```

### Ignored script file

Ignored scripts can be beneficial for loaded scripts if necessary, but they will never be loaded as modules by Axis.

```
_ignored.js
```

## Invalid name

The name of a module can only contain alphabetic characters and therefore not numerals.

### Examples of invalid name

```
example1.js
```

or

```
example (2).js
```

# Writing script modules

Simple example of module for `^1.5.0`

```js

class Create {
    constructor() {
        this.versions = ['1.5.1'];
    }

    onStart(Client) {
        console.log('Starting...');
        return true;
    }

    onLoad(Client) {
        console.log('Loaded!');
    }
}

module.exports = new Create();
```

## Module Properties

|  property | required |    type    |                              description                             |
|:---------:|:--------:|:----------:|:--------------------------------------------------------------------:|
| .versions |   true   | `Object[]` | List of supported versions.                                          |
| .commands |   false  | `Object[]` | The following is a list of commands that should be added to the bot. |

### this.versions

`this.versions` is the list of supported Axis versions. Axis will not load modules with unsupported versions.

Example usage of `this.versions`:

```js
const Fs = require('fs');

let axisVersion = 'Unknown';

class Create {
    constructor() {
        // Assign supported versions
        this.versions = ['1.4.1','1.4.2','1.4.3','1.5.0','1.5.1'];
    }
    
    // 1.5.x
    onStart(Client) {
        // Get current version from config
        axisVersion = Client.AxisUtility.getConfig().version;

        let Module = null;
        
        // Use external scripts to perform actions for different versions
        const FindScript = Fs.readdirSync("../modules/yourModuleFolder/").find(file => file === `module.${axisVersion}.js` );
        if(FindScript) { Module = require(`module.${axisVersion}.js`); } 

        console.log('Starting...');
        return FindScript ? Module.execute() : false;
    }

    onLoad(Client) {
        console.log(`Loaded! you're running Axis v${axisVersion}`);
    }

    // 1.4.x
    start(Client) {
        return this.onStart(Client);
    }

    loaded(Client) {
        return this.onLoad(Client);
    }
}

module.exports = new Create();
```

### this.commands

`this.commands` is an array of command objects that will be registered to bot. This can be MessageCommands or InteractionCommands(SlashCommands).

Making commands with command builders:

```js
const { MessageCommandBuilder, InteractionCommandBuilder } = require('../scripts/builders');

class Create {
    constructor() {
        this.versions = ['1.5.1'];
    }

    onStart(Client) {
        return true;
        this.commands = [
            // Make Message command
            new MessageCommandBuilder()
                .setName('command')
                .setDescription('Optional command description')
                .setExecute((args, message, Client) => message.reply(`Test command!`)),

            // Make slash command
            new InteractionCommandBuilder()
                .setCommand(SlashCommandBuilder => SlashCommandBuilder
                    .setName('command')
                    .setDescription('Required command description')
                )
                .setExecute((interaction, Client) => interaction.reply(`Test Command`))
        ]
    }
}

module.exports = new Create();
```

## Module methods

|     methods    | required |     arguments    |       return       |                                        description                                        |
|:--------------:|:--------:|:----------------:|:------------------:|:-----------------------------------------------------------------------------------------:|
|  onStart() |   true   | `Client<Object>` | `boolean` | This will be executed when loading the module. Return `true` if it's successfully loaded. `This can be async.` |
| onLoad() |   false  | `Client<Object>` |   `void`  | This will be executed after all modules are loaded. `This can be async.` |

### onSart()

Example usage of `onStart()`:

```js
class Create {
    constructor() {
        this.versions = ['1.5.1'];
    }

    onStart(Client) {
        return true; // Return true if module has started
    }
}

module.exports = new Create();
```

### onLoad()

Example usage of `.onLoad()`:

```js
class Create {
    constructor() {
        this.versions = ['1.5.1'];
    }

    onStart(Client) {
        return true; // Return true if module was loaded
    }

    onLoad(Client) {
        console.log('A module was loaded!');
    }
}

module.exports = new Create();
```