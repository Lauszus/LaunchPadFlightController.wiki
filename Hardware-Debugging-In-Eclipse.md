In order to use hardware debugging you will first need to install OpenOCD as described in the [README](https://github.com/Lauszus/LaunchPadFlightController#debug-application).

First you need to setup a Debug Configuration for GDB:

[[images/debug/Debug_Configuration_GDB_Main.png]]

[[images/debug/Debug_Configuration_GDB_Debugger.png]]

[[images/debug/Debug_Configuration_GDB_Startup.png]]

Now setup an External Tools to clean and build with DEBUG enabled using Make:

[[images/debug/External_Tools_Configuration_Make_Flash_Clean_Debug_Main.png]]

[[images/debug/External_Tools_Configuration_Make_Flash_Clean_Debug_Build.png]]

[[images/debug/External_Tools_Configuration_Make_Flash_Clean_Debug_Environment.png]]

Now setup another External Tool to run OpenOCD:

[[images/debug/External_Tools_Configuration_OpenOCD_Main.png]]

Finally setup two Run Configurations. The first one starts the OpenOCD server and starts GDB and the second one cleans and builds the project with DEBUG enabled:

[[images/debug/Run_Configuration_OpenOCD.png]]

[[images/debug/Run_Configuration_OpenOCD_Clean.png]]
