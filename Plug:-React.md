The **React** plug adds commands to cord. They are organized into files inside the `comms` folder.

### `config.json` Configuration

```js
"React": {
  "enabled": true,
  "debug": false,
  
  "prefix": "~",
  "comms": {
    "<comm-id>": {
      "enabled": true,
      "<comm-config>": value,
      // ...
    },
    // ...
  }
}
```

- `prefix`: Optional (default: `~`). Prefix used for non-regex commands.
- `<comm-id>`: Name of the command file to load. For example `basic` to load `comms/basic.js`.
- `<comm-config>`: Additional configuration values which can be accessed by the command.

### Custom commands

For an even quicker crash course on commands, simply look at [`comms/test.js`](https://github.com/copygirl/cord/blob/master/comms/test.js).

Each exported property will add one command to cord:

```js
let { Action } = require("../sockets/Socket");
module.exports = {
  about: "I'm cord v2.2, a bot written by copygirl.",
  help: (sender) => [ Action, "hugs ", sender, "!" ],
};
// or
exports.about = "I'm cord v2.2, a bot written by copygirl.";
exports.help = (sender) => [ Action, "hugs ", sender, "!" ];
// or
exports.about = {
  help: "Display info about this bot.",
  action: "I'm cord v2.2, a bot written by copygirl."
};
exports.help = {
  help: "Helps you out by giving you a biiig hug~!",
  action: (sender) => [ Action, "hugs ", sender, "!" ]
};
```

They property key can either be plain text or a [regex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions).

```js
exports.help: "No help available.";    // Activated on "~help"
exports[/help/]: "No help available!"; // Any message containing "help"
```

The property value can either be a string (as seen above), an array or a function. When the value is an array, a random entry is picked as a response. Note that functions returning arrays do not behave the same way.

#### Function commands

For more complicated commands, you will have to use functions. Fortunately, cord parses function parameters and passes in appropriate values. The following function parameter names are handled in special ways:

- `cord`: Set to cord's instance.
- `message`: Set to the incoming message object.
- `target`: Set to the target channel object.
- `sender`: Set to the sender user object.
- `config`: Set to the comm's config object (defined in `config.json`).

##### Regular function commands

- `contents`: Set to whole text after the command. Turns off required # of arguments.
- Any additional parameters are handled as required command arguments. (Unless.. well see below!)
- Spread parameters (`...args`, can be any name) will capture 0 or more arguments.

```js
exports.testNone = () => "None!";
// "~none" => "None!"
// "~none foo" => "none: Expected 0 arguments, but got 1."

exports.testOne  = (one) => "One!";
// "~one foo" => "One!"
// "~one foo bar" => "one: Expected 1 argument, but got 2."

exports.testTwo  = (one, two) => "Two!";
// "~two foo bar" => "Two!"
// "~two" => "two: Expected 1 argument, but got 0."

exports.testAny  = (...args) => "Any!";
// "~any" => "Any!"
// "~any foo bar baz" => "Any!"

exports.testTwoOrMore = (one, two, ...args) => "More!";
// "~more foo bar baz" => "More!"
// "~more foo" => "more: Expected 2 arguments, but got 1."
```

##### Regex function commands

- `match`: Set to the matched string.
- `...matches`: Contains all matched strings.
- Any additional parameters are set to the matched groups.

If you set the comm's `name`, it will be listed in `~comms` and available through `~help <name>`:

```js
exports[/1d20/] = {
  name: "rollD20",
  help: "Rolls a 1d20 die.",
  usage: "1d20",
  action: () =>
    Math.floor(Math.random() * 20),
};
```

##### Message parts

Unlike simple response messages made from arrays selecting a random response, functions returning arrays are handled differently. When returning an array from a function, a message object is crated made up of parts from the array. This is useful for creating action-style messages:

```js
let { Action } = require("../sockets/Socket");
exports.hug = (sender) => [ Action, "hugs ", sender, "." ];
```

##### Default parameter values

By default, every non-special argument is a string. Using default parameter values you can define special behavior, such as optional arguments and which type of value you'd like the argument to be.

- `null`: Optional parameter (string or `null` if none)
- Any string: Optional string with default value
- Any number: Optional number with default value
- `Number`: Integer (Yes, Javascript numbers usually include floating point numbers.)
- `Socket`
- `Socket.User`
- `Socket.Channel`
- `Socket.Resolveable`: User or Channel
- `[`**<type>**`]`: Optional parameter (**<type>** or null if none)

```js
let Socket = require("../sockets/Socket");
let { Action, User, Channel } = Socket;

exports.add = (a=Number, b=Number) =>
  `${a} + ${b} = ${a+b}`
// "~add 2 4" => "2 + 4 = 6"

exports.hug = (sender, user=[User]) =>
  (user ? [ Action, "gives ", sender.mention, " a hug." ]
        : [ Action, "gives ", user.mention, " a hug from ", sender, "." ]);
// "~hug" => "* cord gives copygirl a hug."
// "~hug asie" => "* cord gives asie a hug from copygirl."
// "~hug discord:Thog" => "* cord gives @Thog a hug from copygirl."

exports.send = (sender, contents, channel=Channel) => {
  channel.send("Message from ", sender, ": ", contents); };
```