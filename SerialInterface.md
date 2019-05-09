The SerialInterface class of the LCA Sync application is found in the file ArduinoSync.cs. 

The SerialInterface class provides methods for locating, organizing, and connecting to sensor arrays. It uses a Windows management event watcher to automatically detect sensor arrays when they are plugged into the computer so that it can attempt to connect to them, or detect when they are removed so that it can safely remove them from the program. It is implemented using the singleton design pattern, which means that there is only one instance of the class and it is available across the application. It contains a list of ArduinoBoard objects called LCAArduinos, which stores all the sensor arrays currently connected to the computer. It also contains the variable Arduino which returns the ArduinoBoard object for the sensor array currently in-use by the application. An in-use sensor array is the sensor array that the user is currently interacting with in the application. 

# Methods: 

