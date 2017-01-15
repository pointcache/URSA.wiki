This class sends ordered alternative [[Magic methods]], ensuring that the execution order goes 
from top to bottom, for all its children. This is used on Systems stack.

```csharp

public class SystemsExecutor : MonoBehaviour
{
    void OnEnable()
    {
        sendMessageRecursive("orderedOnEnable", transform);
    }
    void FixedUpdate()
    {
        if(Pool<InternalConfig>.First.UpdateAllowed)
            sendMessageRecursive("orderedFixedUpdate", transform);
    }

    void Update()
    {
        if(Pool<InternalConfig>.First.UpdateAllowed)
            sendMessageRecursive("orderedUpdate", transform);
    }

    void sendMessageRecursive(string message, Transform tr)
    {
        int count = tr.childCount;
        for (int i = 0; i < count; i++)
        {
            tr.GetChild(i).SendMessage(message, SendMessageOptions.DontRequireReceiver);
            if (count > 0)
                sendMessageRecursive(message, tr.GetChild(i));
        }
    }
}

```