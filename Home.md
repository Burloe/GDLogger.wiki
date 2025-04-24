# ![GoLogger_Icon_Title](https://github.com/user-attachments/assets/2856b4fb-8d18-49b5-bd60-8a8015b6723a)![](https://img.shields.io/static/v1?label=Godot&message=4.3&color=blue&logo=godotengine)   ![](https://img.shields.io/static/v1?label=Godot&message=4.4&color=blue&logo=godotengine)<br>

**GoLogger** is a simple yet flexible logging framework for *Godot 4.3+*, which captures and store game events(and data) into external `.log` files accessible by both developers and players to aid in development and maintenence of your projects. With minimal setup, it can be quickly integrated into any project to run in the background at all times or log specific events during testing. GoLogger allows you to customize its settings to suit your needs, providing timestamped logs entries that make debugging and investigating issues easier. 

Defining log entries are simple and only requires a string, which can include any data(that can be converted into a string). Formatting strings to include data can be done in multiple ways and is no different than normal. Here are 3 examples that results in the same log entry:
```gdscript
Log.entry("Player's current health: " + str(current_health) + " / " + str(max_health), 1)

Log.entry(str("Player's current health: ", current_health, " / ", max_health), 1)

Log.entry(str("Player's current health: %s / %s" % current_health, max_health), 1)

# Resulting entry: [19:17:27] Player's current health: 74 / 100
```
*The integer value defined after the log entry string dictates which log category(or log file) the entry should be stored in. Each category respectively has their own number at the top-left hand corner in the dock's Category tab.*<br>
![GoLoggerCategoryDock](https://github.com/user-attachments/assets/f4346da0-a9b5-4b00-83ba-147bcfdd3481)<br><br>



## How GoLogger works

GoLogger uses **sessions** to indicate when the plugin is logging or not. Each session creates new log files for every category you've setup with the timestamp of when the session was started. Sessions are also **global**, meaning that stopping a session will start and stop logging for all categories simultaneously. There are three main ways to start and stop sessions. 
* **Using the `autostart` setting** which is on by default.
* **Hotkeys** can perform the three main functions of the plugin - start `Ctrl + Shift + O`, copy - `Ctrl + Shift + U` and stop - `Ctrl + Shift + P`
* **Calling the functions though code**. You can call the functions through code from any script or scene since the script is an autoload.

 The 'Save copy' feature was introduced in v1.2 which allows users to save copies of the logs of an active session into each category's respective `saved_logs` subfolder. When this is initiates, a text prompt is activated for you to specify a name of the copied log. This feature serves two key purposes:
* **Prevent Deletion:** Log files are automatically deleted when the file limit is reached. Saving a copy protects specific logs from being removed. *You can also manually move any log file(s) out of the category folder will of course also prevent deletion.*
* **Preserve Important Data:** When using the **Entry Count Limit** + **Overwrite Entries** options to limit file size, older entries are deleted to make room for new ones. If a bug or unexpected event occurs during playtesting, you can use this feature to save the log without requiring you to stop and start the session or your game without the risk of overwriting the important log entries.

#### Entries
This framework sets up all the logging background systems but it doesn't create log entries automatically. Meaning you are still required to create and add data to your log entries in order for anything to be logged. Despite this, it was designed with a "Set it and forget it" mindset, only requiring a simple setup and then write entries as during the course of the development of your project. As such creating log entries are made to be as simple as writing `print()` statements. See `How to use GoLogger" section for more info. <br> <br>

#### Categories
Categories can be used to divide entries up into different files. This helps to make the logs easier to parse and also doesn't fill logs with tons of entries from several systems in a matter of seconds. You can create, rename and delete categories in the dock panel. Take note of the integer in the top left corner of each category, as this integer is used when you create your entries to log the entry into the desired category. `Log.entry(entry_string: String, category_index: int)`.


## Contribute to the plugin
Pull requests and feature requests are welcome. Please report bugs and issues as well. If you simply don't like the look or user experience in any way, feedback is very helpful and you can open up a discussion here on Github. 
