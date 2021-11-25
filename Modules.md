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

Simple example of module for `1.4.3`

```js

class Create {
    constructor() {
        this.versions = ['1.4.3'];
    }

    async start(Client) {
        console.log('Starting...');
    }

    async loaded(Client) {
        console.log('Loaded!');
    }
}

module.exports = new Create();
```