# An overview
Librum's settings system is rather simple. All the settings are saved in local files, which are managed by Qt's [QSettings](https://doc.qt.io/qt-5/qsettings.html) class. Librum simply provides a wrapper around this, with it's [SettingsService](https://github.com/Librum-Reader/Librum/blob/main/src/application/services/settings_service.hpp) class, abstracting it to 3 operations: read, write and reset.<br><br>
To access any data from the [SettingsService](https://github.com/Librum-Reader/Librum/blob/main/src/application/services/settings_service.hpp), you need to use a **key** which is a enum value representing the setting's name. 

# Strong types
Instead of accessing settings via raw strings, as originally intended, Librum took the approach of using enums to represent all settings (listed [here](https://github.com/Librum-Reader/Librum/blob/main/src/application/common/enums/setting_keys.hpp)). These enums exist just as a convenience to not have to deal with raw strings. Under the hood, each enum key is dynamically converted to a string and stored as such. This is done by using Qt's [QMetaEnum](https://doc.qt.io/qt-5/qmetaenum.html) class.

# Groups
Settings in Librum are separated into groups (e.g. Appearance, General, Shortcuts, ...). Those groups are also enum values, which offers the same benefits as with **keys** (The groups enum is [here](https://github.com/Librum-Reader/Librum/blob/main/src/application/common/enums/setting_groups.hpp)).<br>
Whenever you read or write a setting, you need to specify the group it is in, this is done to get a better structure into the settings system, as well as due to performance benefits.

# Loading default settings
When the user logs into the application, the [SettingsService](https://github.com/Librum-Reader/Librum/blob/main/src/application/services/settings_service.hpp) is notified and loads in values from various default setting files.<br>
Those default setting files are simple json files, containing many default settings, in the format: `"settingName": "settingValue"`. There is a default setting file for each settings group, e.g. "default_appearance_settings.json".<br><br>

When the application starts up and Librum loads these json files into memory, it iterates through their key-value pairs and checks if a setting with this key already exists in the user's unique settings file. If there already is a setting with the given key, nothing happens, but if there is none, Librum adds the key with its corresponding value to the user's settings file.<br>
By doing it this way, the user automatically gets the default settings on the first login, since none of the default keys exist in the user's setting file at that time.<br>
At the same time, the system remains flexible and is able to automatically add new default settings which are introduced by e.g. a new version of Librum to the user's already existing settings.