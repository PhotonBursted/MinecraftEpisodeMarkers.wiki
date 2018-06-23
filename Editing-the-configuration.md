There are two ways in which the configuration can be modified.

## Edit default configuration
This is the standard way to change the configuration. The defaults are set in the `config\load_default.mcfunction` file and are loaded in as soon as the datapack is loaded by Minecraft.

This way of editing configurations does require editing the mcfunction file and reloading the datapack, which also means losing the current progress of the markers.

## Using scoreboards
The datapack is designed in such a way that configuration, current state and display are separated. These three layers are all divided into different scoreboard objectives, namely `EM_config`, `EM_ticker` and `EM_display` respectively.

This means that editing the values in the `EM_config` objective will have no impact on the current running or display state of the markers. This can be used to adapt the values while the marker timer is running.

In order to, for example, edit the amount of minutes it takes for an episode to run out, the following command can be run:

`/scoreboard players set MinutesPerEpisode EM_config <newValue>`

where `newValue` can be any integer.

> Tip: See all configurable values by setting the `EM_config` objective to display on the sidebar.

This won't directly apply the new value and will only affect the timer the next time it tries to load the configured amount. If a direct effect is desired, the `episode_markers:config/apply` function will directly apply the new configuration. This will then actually trash any progress on running timers, just like reloading a data pack would do.