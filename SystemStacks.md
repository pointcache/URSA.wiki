#Intro

URSA uses two types of system stacks a [[Local Systems]] and [[Global Systems]]

*please read articles on systems for expanded info*

![](http://i.imgur.com/zyZR588.png)

##GlobalSystems
* Is a singleton - only first ever found is registered, other leftover instances in scenes are destroyed (for convenience) 
* Consists of core systems
* Holds [[Configs]] and [[PersistentData]]
* Drives the initialization of [[Local Systems]]

##Local Systems

* Exists in each scene as a separate instance (different game rules, gameplay systems etc)
* Holds actual gameplay logic 