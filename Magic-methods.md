URSA makes use of a lot of "magic methods" for systems, the performance impact on small amount of systems
is minimal, and it provides with a much simpler mechanism for events than using complex interfaces/managers.

To use those, you must make sure that their relay component is a parent or on the same GameObject
that your user script is. Just create a method with matching name to receive event.
This is the list of all magic methods and where are they coming from:

***

##[[InitializationEventsReceiver]]

![](http://i.imgur.com/ypQJhzO.png)

* OnGlobalSystemsEnabled()
* OnLoadLocalData()
* OnLoadersEnabled()
* OnSystemsEnabled()
* OnUiEnabled()

These are explained on the page of [[InitializerSystem]]


***

##[[SystemsExecutor]]

* OrderedOnEnable()
* OrderedFixedUpdate()
* OrderedUpdate()
