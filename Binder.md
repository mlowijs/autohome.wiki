Creating a custom binder is done by extending the `Binder` class.
This class contains a few functions that must or could be overridden in your custom binder.

## Functions

### `getType() : string`
This function should return a unique key for your binder. This key is used in the `type` property in the binding on a thing.

### `validateBinding(binding : Binding) : boolean|string`