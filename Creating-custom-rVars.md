To start creating your own [[Reactive Variables]] take a look at 

![](http://i.imgur.com/LoXaNK3.png)

1. Move it somewhere outside of URSA folder.
2. Open `CustomRVars` file.
3. Duplicate this block , uncomment it , and fill in your own type

```csharp

/*
[Serializable]
public class r_TYPE : rVar<TYPE>
{
    public r_TYPE() : base() {}
    public r_TYPE(TYPE initialValue): base(initialValue){}
    public static implicit operator TYPE(r_TYPE var) {  return var.Value; }
}
*/


[Serializable]
public class r_Vector6 : rVar<Vector6>
{
    public r_Vector6 () : base() {}
    public r_Vector6 (Vector6 initialValue): base(initialValue){}
    public static implicit operator Vector6(r_Vector6 var) {  return var.Value; }
}

```

4. Open `CustomRVarsDrawers` file
5. Uncomment this block and add your custom types on top

```csharp

/*
[UnityEditor.CustomPropertyDrawer(typeof(r_TYPE1))]
[UnityEditor.CustomPropertyDrawer(typeof(r_TYPE2))]
[UnityEditor.CustomPropertyDrawer(typeof(r_TYPE3))]
public class ExtendInspectorDisplayDrawer : rVarDrawer { } 
*/

/*
[UnityEditor.CustomPropertyDrawer(typeof(r_TYPE1))]
[UnityEditor.CustomPropertyDrawer(typeof(r_TYPE2))]
*/
[UnityEditor.CustomPropertyDrawer(typeof(r_Vector6))]
public class ExtendInspectorDisplayDrawer : rVarDrawer { } 

```

Done.