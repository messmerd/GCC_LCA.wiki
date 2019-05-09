The SerialInterface class of the LCA Sync application is found in the file ArduinoSync.cs. 

The SerialInterface class provides methods for locating, organizing, and connecting to sensor arrays. It uses a Windows management event watcher to automatically detect sensor arrays when they are plugged into the computer so that it can attempt to connect to them, or detect when they are removed so that it can safely remove them from the program. It is implemented using the singleton design pattern, which means that there is only one instance of the class and it is available across the application. It contains a list of ArduinoBoard objects called LCAArduinos, which stores all the sensor arrays currently connected to the computer. It also contains the variable Arduino which returns the ArduinoBoard object for the sensor array currently in-use by the application. An in-use sensor array is the sensor array that the user is currently interacting with in the application. 

# Methods: 

### `ArduinoBoard(ManagementBaseObject device)`
This is the constructor for the class. It uses the device parameter to find the serial port name, USB VID, USB PID, and Arduino type. 

### `~ArduinoBoard()`
This is the destructor for the class. 

### `async Task Communicate(DATACATEGORY cat, SUBCATEGORY subcat, ACTION action, object data = null, double timeoutLength = -1.0)` 
This method provides the main way to write to variables on the Arduino, request data, send commands, etc.  
It is very easy-to-use because it abstracts the task of communication. The DATACATEGORY, SUBCATEGORY, and ACTION enums make the task of telling it want you want to do relatively easy. The optional data parameter is used when you want to write data to a variable on the Arduino, for example. The timeoutLength parameter lets you tell it how long you are willing to wait (in milliseconds) before you receive a response from the Arduino. If you do not specify a timeoutLength, the _GetTimeoutLength method will be used to determine it. 
 
The method works by first calling the method CommunicateRaw, which does all the work of communicating with the Arduino. Once a response from the Arduino is received, the Communicate method will process the data and update the ArduinoBoard's copies of the Arduino variables. When these variables (SamplePeriod, TestDuration, TestStarted, etc.) are changed, the ArduinoDataChanged event is invoked. The Main class (the GUI's class) has a handler that will update UI controls when these variables change. 
 
If the Communicate method is successful, it won't return anything. But if an error occurs, it will throw an ArduinoCommunicationException exception which contains information about what went wrong. 
If you are calling the method from the Main class, the proper way to do it is: 

```
try
{
    await serial.Arduino.Communicate(DATACATEGORY.<your category>, SUBCATEGORY.<your subcategory>, ACTION.<your action>, <your data>, <optional: your timeout length>); 
}
catch 
{
    // Handle exception here 
}
```

### `Task<List<byte>> CommunicateRaw(DATACATEGORY cat, SUBCATEGORY subcat, ACTION action, object data = null, double timeoutLength = -1.0)`
The backbone behind the Communicate method. First it acquires a lock to ensure that no other threads try to communicate with the Arduino while it does. Then it uses the SendData method to send data to the Arduino, and it uses Task.Delay to start waiting for the length of the timeout. When a response is received from the Arduino, it is handled by the event handler, arduinoBoard_DataReceived. This event handler saves the response data and cancels the Task.Delay back in CommunicateRaw so that it doesn't wait for the full timeout duration if a response is received before then. Once the response is received from the Arduino, it releases its lock and returns the raw response data as a list of bytes. 

### `void SendData(byte[] data)`
Sends data to an Arduino. Before sending the data, it adds the start-of-text (sot) and end-of-text (eot) bytes to the beginning and end of the byte array, respectively. 

### `void SendData(DATACATEGORY cat, SUBCATEGORY subcat, ACTION action, object data = null)`
This overloaded SendData method provides some more abstraction. It converts the more user-friendly enum-based DATACATEGORY, SUBCATEGORY, ACTION way of specifying what you want to send to the Arduino into an array of bytes which is fed to SendData(byte[] data). The CommunicateRaw method uses this overload.  

### `async Task Ping(double timeoutLength = -1)`
Sends a ping to the Arduino and waits for a response. This can also be done using the Communicate method, but this method makes it a little easier. 

### `async Task ReadConfig()` 
Reads the config information on the Arduino and updates the ArduinoBoard object's copies of them. This can also be done using the Communicate method, but this method makes it a little easier. 

### `double _GetTimeoutLength(DATACATEGORY cat, SUBCATEGORY subcat, ACTION action, object data = null)` 
This method is currently a placeholder, but it could return a recommended timeout length based on what kind of communication you're trying to do, since the amount of time the Arduino needs to respond depends on that. 

### `void OpenConnection()`

### `void CloseConnection()`

### `void arduinoBoard_DataReceived(object sender, SerialDataReceivedEventArgs e)` 

### `void ProcessOneWayData(List<byte> data)` 

### `string BytesToString(List<byte> bytes)` 

### `string BytesToString(object bytes)` 

### `string BytesToString(byte[] bytes)`

### `List<byte> StringToBytes(string str)` 

### `override bool Equals(object obj)`

### `override int GetHashCode()` 



