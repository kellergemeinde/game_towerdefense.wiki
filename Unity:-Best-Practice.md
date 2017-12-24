# Empty Component
Please inherit from `Project.Behaviour` instead of `UnityEngine.MonoBehaviour`.
```csharp
namespace Project {
    public class NewComponent : Behaviour { }
}
```
# Empty Network Component
Please inherit from `Project.NetworkBehaviour` instead of `UnityEngine.NetworkBehaviour`.
```csharp
namespace Project {
    public class NewComponent : NetworkBehaviour{ }
}
```
# Empty Class
Please create your class inside the namespace `Project` followed by your current working path.
```csharp
namespace Project.Folder.Subfolder {
    public class Example{ }
}
```
# Empty Struct
Please create your class inside the namespace `Project` followed by your current working path.
```csharp
namespace Project.Folder.Subfolder {
    public struct Example{ }
}
```