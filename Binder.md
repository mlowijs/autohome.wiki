Creating a custom binder is done by extending the `Binder` class.
This class contains a few functions that must or can be overridden in your custom binder.

## Abstract functions
### `bind(thing: Thing, binding: Binding): boolean`
Must be overridden. Can be used to perform setup of the binding. Returning `false` from this function will discard this binding.

### `getType(): string`
Must be overridden to return a unique key for your binder. This key is used in the `type` property in the binding on a thing.

## Virtual functions
### `validateBinding(binding: Binding): boolean|string`
Can be overridden to validate properties of a binding. Return the name of an invalid property to log it as an error and discard the binding, or `true` if the properties are valid and binding can be performed. Will return `true` if not overridden.