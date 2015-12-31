Things represent things in your house.

## Properties
| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| bindings | array | no | List of bindings for the thing. |
| name | string | no | Human-readable name of the thing. |
| valueSet | `function(oldValue: any, things: [Thing])` | no | Called when the value of the thing is set. `this` is the thing. |

## Value
When setting the value of a thing, if the value is a `string`, a parser will try to determine the type of the value. The table below outlines which types the value could be converted to.

| Value | Will become of type |
| ----- | ------------------- |
| `"true"`, `"false"` | boolean |
| Strings with [Moment.js format](http://momentjs.com/docs/#/displaying/) `"YYYY-MM-ddTHH:mm:ss.SSSZZ"` | Date |
| `"10"`, `"5.34"`, `"3.14e12"` | number |
| Any other string. | string |

## Example
```javascript
module.exports = {
    name: "Test dingetje 2",
    bindings: [
        {
            type: "http",
            initialize: true,
            interval: 300,
            transform: (data) => JSON.parse(data).main.temp,
            url: "http://api.openweathermap.org/data/2.5/weather?q=Zwolle,nl&appid=c440dff2a92e5ca46159f2fe3e67fda9&units=metric"
        }
    ],

    valueSet(oldValue, things) {
        console.log(`My new value is: '${this.value}'`);
    }
};
```