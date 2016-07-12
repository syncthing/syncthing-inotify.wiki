### Simple Explanation

Syncthing-inotify listens to changes to your Syncthing folders. Whenever a change happens, e.g. you create a new folder or save a file, Syncthing-Inotify will inform Syncthing to scan the relevant folder or file. Therefore near real-time synchronisation can be achieved.

### Technical Explanation

The driving force behind Syncthing-Inotify is based on reading from a go channel.
This can contain events from the [filesystem](https://github.com/syncthing/syncthing-inotify/blob/fa6ba15cbdfab99efc3d5ce26e711266c8ff0402/syncwatcher.go#L617) and from [Syncthing](https://github.com/syncthing/syncthing-inotify/blob/fa6ba15cbdfab99efc3d5ce26e711266c8ff0402/syncwatcher.go#L598).
If no changes occur after some [timeout](https://github.com/syncthing/syncthing-inotify/blob/fa6ba15cbdfab99efc3d5ce26e711266c8ff0402/syncwatcher.go#L633) we check if something needs to be done.

On any filesystem or Syncthing event, we set the timeout value to 500ms. This is the timeframe that will aggregated all changes before sending an index request to Syncthing. It has two purposes:

1. Accumulate filesystem changes in a single rest request. This is pretty smart as it will use a heuristic to index an entire folder, a folder hierarchy or individual files. The filesystem hierarchy is used to filter redundant events (e.g. if `f` is a new folder, all changes within f can be filtered). We also filter patterns that are matched by custom ignore patterns listed in Syncthing.
2. Filter filesystem events that are caused by Syncthing. This is a bit complex because we can receive filesystem events before Syncthing informs us about a 'finish' event (and the other way around).

When no changes happen after all this filtering, we put inotify in a deep sleep. This is based on the delay scan interval. Basically, inotify tells Syncthing it should not rescan unless we tell it so. However, we cannot set this delay scan interval to infinite because if inotify exits, Syncthing would never scan the folder again. Therefore, the default value is set to 1h and inotify will renew this lease every 59m55s (which is in fact the timeout of the deep sleep). This delay request uses the .stfolder file because we know it exists and is empty (thus very cheap to check by Syncthing).
Note that every filesystem event, which cause a scan request, will automatically delay the rescan interval (so no scan of .stfolder is required for the next 59m55s).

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
As long as it's running, Syncthing-inotify will automatically extend the rescan interval set by Syncthing. Therefore you do not need to modify the rescan interval yourself. Syncthing-inotify manages to do this by periodically informing Syncthing to not scan the folders (1 hour per default). This rescan delay can be tweaked using the `-delay-scan` option.

### Exit codes

- 0 and 2 mean a clean exit
- 1 means a fatal error
- 3 means we request a restart from the parent process

### Repositories
Syncthing-inotify is part of the [arch linux official packages](https://www.archlinux.org/packages/?name=syncthing-inotify)
