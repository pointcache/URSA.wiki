A wrapper around any type that will:

* Raise `OnChanged` event.
* Fully serialized by Unity and [[FullSerializer]]
* Changing value in inspector will raise event as well, thus its fully reactive.
* Can be registered in [[Console]]
* Are the only type of variable supported by [[Config]] objects.

This functionality however (due to how Unity handles generic types and inspectors) comes at a price.
If you need to create a reactive variable of custom type, read [[Creating custom rVars]] .

These are implemented after [UniRx](https://github.com/neuecc/UniRx) Reactive Properties.