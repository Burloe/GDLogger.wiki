## How GoLogger works
#### Entries
This framework sets up all the logging background systems but it doesn't create log entries automatically. Meaning you are still required to create and add data to your log entries in order for anything to be logged. Despite this, it was designed with a "Set it and forget it" mindset, only requiring a simple setup and then write entries as during the course of the development of your project. As such creating log entries are made to be as simple as writing `print()` statements. See `How to use GoLogger" section for more info. <br> <br>

#### Categories
Categories can be used to divide entries up into different files. This helps to make the logs easier to parse and also doesn't fill logs with tons of entries from several systems in a matter of seconds. You can create, rename and delete categories in the dock panel. Take note of the integer in the top left corner of each category, as this integer is used when you create your entries to log the entry into the desired category. `Log.entry(entry_string: String, category_index: int)`.

#### Sessions
GoLogger uses 'sessions' to indicate when the plugin is logging or not. Each session creates new log files for every category you've setup with the timestamp of when the session was started. Sessions are also **global**, meaning that stopping a session will start and stop logging for all categories simultaneously. There are three main ways to start and stop sessions. 
* **Using the `autostart` setting** which is on by default.
* **Hotkeys** can perform the three main functions of the plugin - start `Ctrl + Shift + O`, copy - `Ctrl + Shift + U` and stop - `Ctrl + Shift + P`
* **Calling the functions though code**. You can call the functions through code from any script or scene since the script is an autoload.

 The 'Save copy' feature was introduced in v1.2 which allows users to save copies of the logs of an active session into each category's respective `saved_logs` subfolder. When this is initiates, a text prompt is activated for you to specify a name of the copied log. This feature serves two key purposes:
* **Prevent Deletion:** Log files are automatically deleted when the file limit is reached. Saving a copy protects specific logs from being removed. *You can also manually move any log file(s) out of the category folder will of course also prevent deletion.*
* **Preserve Important Data:** When using the **Entry Count Limit** + **Overwrite Entries** options to limit file size, older entries are deleted to make room for new ones. If a bug or unexpected event occurs during playtesting, you can use this feature to save the log without requiring you to stop and start the session or your game without the risk of overwriting the important log entries.



## How to use GoLogger:
### Setup:
Simply installing the plugin will setup the logging framework automatically. The default method to limit the file size is to overwrite entries when the entry count exceeds the entry count limit, all of this can be changed in the dock. By default, two categories are added for `game` and `player`, but you can change categories in the dock panel. 

### **Example usage of the main functions:**<br>
Concatenating data and strings can be done though many ways, and creating strings for log entries are no different. Use your preferred method, but below are some examples of how to use the main methods of this framework.
```gdscript
# General use, simply starts the session. Hotkey:  Ctrl + Shift + O
Log.start_session()
# Starts session 1.2 seconds after the call. Requires the use of 'await'.
await Log.start_session(1.2)

# No category_index defined > defaults to category 0("game" category by default).
Log.entry(str("Current game time: ", time_of_day))
# Resulting entry : [19:17:27] Current game time: 16.30

# Logs into category 1("player" category by default). 3 ways to format the same string.
Log.entry("Current Player health: " + str(current_health) + "/" + str(max_health), 1)
Log.entry(str("Current Player health: ", current_health, "/", max_health), 1)
Log.entry(str("Current Player health: %s/%s" % current_health, max_health), 1)
# Resulting entry: [19:17:27] Current Player health: 74/100

# Copy session anytime the "player_death" signal is emitted. Hotkey:  Ctrl + Shift + U
func _on_player_death() -> void:
  Log.save_copy()

# Stops an active session. Hotkey:  Ctrl + Shift + P
Log.stop_session() 
```
*The index of every category is shown in the "Categories" tab of the dock at the top left of each category.* <br>


### **Creating log entries with data:**<br>
**Simply installing GoLogger will not log any entries or data**. This plugin is a framework for you to define your own log entries in your code as you develop your project. Entries are simple strings, meaning any data that can be converted to a string by using `str(data)` can be added to an entry.<br>

When creating a log entry, you only need to create a string and concatenate any data you need. The only need to be mindful of specifying the `category_index` which depends on the categories you use. If you for example want to log the current time in your game and the players current position in two separate entries when you've loaded your game(also assuming you have the default categories). See the `Example Usage of the main functions` paragraph for real world examples of how entries can be made.<br><br>
*Without defining a `category_index` when creating log entries(i.e. `Log.entry("This is a log entry.")`). Entries are logged into the category with the index 0.*<br><br>

## Managing log categories:
GoLogger will create directories for each category in the dock's "category" tab. By default, a "game" and a "player" category is added for you but you can add, remove or rename them to fit your needs. The top-left number of each category is the `category_index` which you use whenever you create log entries in your code. When your project runs, folders are created with the name of each category within the `base_directory` and ones a session is started. A .log file is created for each category and is stored in the category's folder.<br><br>
![GoLoggerCategoryDock](https://github.com/user-attachments/assets/f4346da0-a9b5-4b00-83ba-147bcfdd3481)

*Notes:*
* *Locked categories are deleted when using the Reset button. The lock button just disables the text field, apply and delete buttons.*
* *Folders for categories created by the plugin aren't deleted when you delete a category in the dock. This is to prevent accidental deletion of log files. It's best to open the directory using the "Open" button and manually delete the corresponding folder of any deleted category.*
!*