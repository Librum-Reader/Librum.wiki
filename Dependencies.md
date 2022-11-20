Librum tries to have as few dependencies as possible while also keeping them up to date. Librum currently relies on only three libraries which are:
- Qt5
- boost-ext::di
- googletest

All dependencies (except Qt5) are build from source (see [libs](https://github.com/Librum-Reader/Librum/tree/main/libs) folder) and compiled directly into the application to avoid any cross platform compatibility issues.

# Qt5
Librum heavily uses Qt5 all over the application, e.g.:
- For the GUI
- For more types with higher abstractions (e.g. QDateTime, QString, ...)
- For communication across classes and layers via signals and slots

# boost-ext::di
Librum uses dependency injection in order to archive a better testable and less coupled system, therefor it uses the dependency injection library boost-ext::di. It simplifies construction dependencies, thus making the actual injection much less painful.
<br>

# googletest
As a testing framework, Librum uses googletest (and googlemock).