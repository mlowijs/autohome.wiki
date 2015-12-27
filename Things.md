Things represent things in your house.

## Properties
| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| bindings | array | no | List of bindings for the thing. |
| name | string | no | Human-readable name of the thing. |
| valueSet | function | no | Called when the value of the thing is set. |

## Value
When setting the value of a thing, if the value is a `string`, a parser will try to determine the type of the value. The table below outlines which types the value could be converted to.

| Value | Will become of type |
| ----- | ------------------- |
| `"true"`, `"false"` | boolean |
| `"2015-01-01"`, `"2015-01-01T12:53:37"`, `"2015-01-01T12:53:37.12345"`, `"2015-01-01T12:53:37+0200"`, `"2015-01-01T12:53:37.12345+0200"` | Date |
| `"10"`, `"5.34"`, `"3.14e12"` | number |
| Any other string. | string |