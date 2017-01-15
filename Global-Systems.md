Global systems is a structured initialization set of data and systems that will persist throughout app life cycle.

![](http://i.imgur.com/XytfOGL.png)

Naming of certain objects is important for [[InitializerSystem]], be careful.

Hierarchy: (* - gameobject, -> contains script)
* GlobalSystems
   -> [[GlobalSystemsLoader]]
   * EventSystem - standard unity event system, to avoid duplication one is placed directly on global stack
   * Initializer -> [[InitializerSystem]] the core of initialization sequence
      * Pool -> [[ComponentPool]]
      * Configs - simply holds [[Configs]]
      * PersistentData -> [[PersistentDataSystem]] , holds data as children and is a system itself
      * Systems - this object is disabled, and is enabled by [[InitializerSystem]] after all data is loaded.
         * [[SaveSystem]]
         * [[Database]]
         * [[ConfigSystem]]
         * [[ConfiguratorSystem]]
         * [[Ursa Console]]
         * [[Debug System]]