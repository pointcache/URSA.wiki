Local Systems are a simple stack of two types of [[System]]s 
* [[Loaders]] 
* [[System]]s

![](http://i.imgur.com/JTvUz7U.png)

Children of the root must start disabled.
Root uses [[InitializationEventsReceiver]] with LocalSystemsInitializer to startup systems.
Root has [[SystemsExecutor]] that allows you to have ordered execution inside your systems.