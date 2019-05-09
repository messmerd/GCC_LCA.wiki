The Main class of the LCA Sync application is found in the file Form1.cs.

The Main class inherits from the Windows.Form Class, and represents the window for the application’s user interface and also contains methods related to the user interface. Its constructor sets up the application by creating a singleton-patterned SerialInterface object, adding some event handlers to controls, loading languages from the lang subfolder on the application’s startup path, starting SerialInterface’s Windows management event watcher which triggers an event when it detects that one of our sensor packages has been connected or disconnected from the computer, and using SerialInterface’s ActivateAllArduinos method to search for all sensor arrays that are currently plugged into the computer and attempting to connect to them. Nearly all of the Main class’s methods are event handlers for control events such as mouse clicks or methods that refresh certain control objects.  
 
# Methods: 

 