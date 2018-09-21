//TODO: write a first sentence.

1. Download the plugin from wherever, place it wherever.
2. Run `goaurum mkplugin $PLUGIN_PATH` to compile the plugins into `.so` files. ($PLUGIN_PATH is optional, left blank it will be set to `./`.)
3. Place the new .so plugins into the `$BOTNAME/plugins` directory
4. Reload the plugins
	- Run `!reloadplugins` (requires discord server administrator perms)
	- Restart the bot