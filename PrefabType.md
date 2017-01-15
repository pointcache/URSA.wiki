A script acting as a marker for [[PrefabTools]] to work with
```csharp

[DisallowMultipleComponent]
public class PrefabType : MonoBehaviour {

    public ObjType type;

    public enum ObjType {
        entity,
        @static,
        light,
        volume,
        fx,
        npc
    }

}

```