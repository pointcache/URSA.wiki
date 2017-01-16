It is a type of [[rVar]] that is used to serialize references to other [[Component]]s.

[[SaveSystem]] handles serialization and deserialization of the references provided that referenced
object is included in the [[SaveObject]].
This means you have to use CompRef for linking when needed, like inventories, loadouts etc.

For serialization of CompRef URSA uses CompRefSerializationProcessor class,
that is used by [[FullSerializer]].