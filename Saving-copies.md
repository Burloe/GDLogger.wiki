In addition to `start_session()` and `stop_session()`, you can also use `save_copy(_name: String)` so you can save a separate log file without the need of stopping and restarting a new session. The idea behind this feature is to be able to save a copy of the current session in case something happens that you want to save in a separate log file that isn't deleted automatically. These files are saved with the name you pass in, followed by a date and timestamp. These files are stored in a subfolder of your normal .log files, and as such. They're excluded from being automatically deleted/overwritten by any log management feature.

When you save a copy, all categories you've setup will save a snapshot of the active session in their sub folders located in `user://GoLogger/*Your_Category*/saved_logs`. All of them have the same name and timestamp across all categories for easy identification.

***
### Conditionally save copies programmatically:

For example, if you want to save a log session every time your player dies, a bug occurs or some unexpected value was used or returned. You can easily setup a way for a copy to be created automatically.
```gdscript
# Signal example - On player death
func _on_player_death(source: Enemy, damage: float) -> void:
    Log.save_copy("PlayerDeath")

# Unexpected value example - HP out of range
var current_hp: float = 100:
    set(value):
        current_hp = value
        if current_hp > max_hp:
            Log.save_copy("PlayerHPBug")
```

***

### Manually save copies with hotkey:
Simply press `Ctrl + Shift + U`(by default) which brings up a popup for you to manually enter a name. Any session timer or log management method is paused during the time the popup is active. 