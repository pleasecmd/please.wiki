Please uses [CNF](https://command-not-found.com) as a fallback, when there are no other installation method is available.

## Safe mode

In safe mode, Please fetches installation data from CNF, parses it to get the package names, and then installs them. Safe mode is enabled by default. Currently, the following operating systems are supported in safe mode:

- macOS
- Ubuntu
- Debian
- Raspbian
- Arch
- Alpine

Feel free to make a PR if you want to add your favorite OS to the list. Check [cnf/linux](https://github.com/pleasecmd/please/blob/master/cnf/linux.js) and [os/managers](https://github.com/pleasecmd/please/tree/master/os/managers) to learn more.

## Unsafe mode

In unsafe mode, Please first tries to parse the installation command fetched from CNF, if the parsing fails then Please proceeds to trust the fetched installation command and to execute it directly.