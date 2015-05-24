### Starting Syncthing-Inotify
The following enumeration shows the preferred way to start Syncthing-Inotify:

1. Start without parameters. Syncthing-Inotify will guess your Syncthing path and sniff the API key from the config file.
1. Use `-home`
1. Use `-api-stdin`
1. Use `user` and `password-stdin`
1. Use `-api`
1. Use `user` and `password`
1. Use `-csrf`

### Exit codes

- 0 and 2 mean a clean exit
- 1 means a fatal error
- 3 means we request a restart from the parent process