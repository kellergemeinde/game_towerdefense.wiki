# Empty Component
Please inherit from `Project.Behaviour` instead of `UnityEngine.MonoBehaviour`.
```csharp
namespace Project {
    class NewComponent : Behaviour { }
}
```

# Empty Network Component
Please inherit from `Project.NetworkBehaviour` instead of `UnityEngine.NetworkBehaviour`.
```csharp
namespace Project {
    class NewComponent : NetworkBehaviour{ }
}
```