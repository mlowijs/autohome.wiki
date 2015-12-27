Things represent things in your house.

## Value
The value of a thing can be 'set' or 'committed'. Setting a value means the value of the thing is updated internally. Committing a value means the value is updated internally and also broadcasted to the bindings associated with the thing.

## Properties
| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| bindings | array | no | List of bindings for the thing. |
| name | string | no | Human-readable name of the thing. |
| valueSet | function | no | Called when the value of the thing is set. |