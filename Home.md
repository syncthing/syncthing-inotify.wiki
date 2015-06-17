### Starting Syncthing-Inotify
The following enumeration shows the preferred way to start Syncthing-Inotify:

1. Start without parameters. Syncthing-Inotify will guess your Syncthing path and sniff the API key from the config file.
1. Use `-home`
1. Use `-api-stdin`
1. Use `user` and `password-stdin`
1. Use `-api`
1. Use `user` and `password`
1. Use `-csrf`

### Extending the rescan interval of Syncthing
As long as it's running, Syncthing-inotify will automatically extend the rescan interval set by Syncthing. Therefore you do not need to modify the rescan interval yourself. Syncthing-inotify manages to do this by periodically informing Syncthing to not scan the folders (1 day per default). This rescan delay can be tweaked using the `-delay-scan` option.

### Exit codes

- 0 and 2 mean a clean exit
- 1 means a fatal error
- 3 means we request a restart from the parent process