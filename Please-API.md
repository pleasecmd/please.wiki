Please API can be imported and used on any of the JavaScript files in the Please repository, there is no need to install it. The please API can be accessed under `@please.dev/lib` namespace.

## Core

Please `core` exports three functions:

### core

```JavaScript
const { core } = require("@please.dev/lib/core");
core({ argv, cargv })
```

The `core` async function gets parsed please arguments in `argv`, and raw command arguments in `cargv`. It reads the please configuration, bootstraps the repository, and finally runs the command using the `@please.dev/lib/core/run` function.

### run

```JavaScript
const { run } = require("@please.dev/lib/core/run");
run(command, argv, config);
```

The `run` async function expects a `command` name, an `argv` to be passed to the command, and the please specific `config` argument. It checks for the existence of the `command` in the current environment, if it exists it will be spawned and the process will be returned, otherwise depending on the configuration, one of the `install`, `prebuilt`, `build` or `script` files (if found) will run. If method is script, the `run` function of the script gets executed and the result is returned, otherwise the `command` is spawned and returned after the installation is complete.

### getCommand

```JavaScript
const { getCommand } = require("@please.dev/lib/core/get");
getCommand(command, config);
```

The `getCommand` async function expects a `command` name and the please specific `config` argument. It checks for the preferred installation method in the `config`, gets appropriate file names for the current environment, runs the first matched file and returns the result.

## Utils

The utils submodule provides a few useful functions for doing simple but repetitive tasks.

### sudo

```JavaScript
const { sudo } = require("@please.dev/lib/utils/sudo");
sudo(command);
```

The `sudo` function expects a `command` name or a full `command`. It checks if the user is `root`, and if the `sudo` command is available. If both checks pass, it will prefix the input command with `sudo` and return it.

### home

```JavaScript
const { home } = require("@please.dev/lib/utils/home");
home(...names);
```

The `home` function expects one or more `names`. It joins all the home directory of the current user, and `names` using the `path.join` node module, then returns it as its result.

### spawn

```JavaScript
const { spawn } = require("@please.dev/lib/utils/spawn");
spawn(command, argv, config);
```

The `spawn` command expects a `command` name, an `argv` to be passed to the `command`, and the please `config` argument. It simply checks if the `stdio` should be silenced based on the provided `config` or not, then it will spawn the command using the appropriate `stdio` and return the spawned process.

