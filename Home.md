## kai-dotnet websocket reference

### Connection and Authentication
```csharp

KaiListener.Initialize(); // necessary
KaiListener.Connect();
Kailistener.SendAuth(string moduleId, string moduleSecret); 
// sample moduleSecret value:
// '{"moduleId":"1234", "foregroundProcess": ["chrome"], "capabilitiesPermission": ["gestureData"]}'
// NOTE: moduleId must be same as sent moduleId, and must be a string

// alternatively, there is an auth bypass for DEBUG and MOCK:
// set moduleSecret == "yolo", registered module will have "chrome" as default foregroundProcess
// gestureData as default capability   
```
- On successful authentication `KaiListener.isAuthenticated()` will return true

### Setting Capabilities
- wait till module is authenticated, before setting capabilities

```csharp
while(!KaiListener.isAuthenticated){ Thread.Sleep(500); }
KaiListener.SetCapabilities(KaiCapabilities capability);
```
### Defining and setting the delegate functions
These are the types of delegate functions to be set:
- Error Handler
- Handler for Each type of data received

Example:
```csharp
static void GestureHandler(Gesture gesture, AdditionalInfo info);
// AdditionalInfo contains kaiId and foregroundProcess

// Set the handler function
KaiListener.Gesture = GestureHandler;
```