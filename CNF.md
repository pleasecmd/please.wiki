Please uses [CNF](https://command-not-found.com) as a fallback, when there are no other installation method is available.

## Safe mode

In safe mode, Please fetches installation data from CNF, parses it to get the package names, and then installs them. Safe mode is enabled by default. Currently, the following operating systems are supported in safe mode:

- macOS
- Ubuntu
- Debian
- Raspbian
- Arch
- Alpine

## Unsafe mode

In unsafe mode, Please first tries to parse the installation command fetched from CNF, if the parsing fails then Please proceeds to trust the fetched installation command and to execute it directly.