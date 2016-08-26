Things represent things in your house.

## Properties
| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| bindings | array | no | List of bindings for the thing. |
| name | string | no | Human-readable name of the thing. |
| valueSet | `function(things: Thing[])` | no | Called when the value of the thing is set. |

## Value
A value can either be 'set' or 'pushed'. When a value is 'set', the value of the thing is simply changed to the new value. When a value is 'pushed', the value of the thing is first 'set' and then the "out" bindings on the thing will be notified that the thing has a new value. The default behavior of "in" bindings is to 'push' new values.

When setting the value of a thing, if the value is a `string`, a parser will try to determine the type of the value. The table below outlines which types the value could be converted to.

| Value | Will become of type |
| ----- | ------------------- |
| `"true"`, `"false"` | `Boolean` |
| Strings with [Moment.js format](http://momentjs.com/docs/#/displaying/) `"YYYY-MM-ddTHH:mm:ss.SSSZZ"` | `Date` |
| `"10"`, `"5.34"`, `"3.14e12"` | `number` |
| Any other string. | `string` |
| Any other type. | unchanged |

## Example
```javascript
module.exports = {
    name: "Test thing",
    bindings: [
        {
            type: "http",
            initialize: true,
            interval: 300,
            transform(data) { JSON.parse(data).main.temp },
            url: "http://api.openweathermap.org/data/2.5/weather?q=Zwolle,nl&appid=c440dff2a92e5ca46159f2fe3e67fda9&units=metric"
        },
        {
            type: "rfxcom",
            direction: "out",
            packetType: "lighting2",
            subType: "ac",
            id: 0x1068426,
            unit: 1,
        },
    ],

    valueSet() {
        console.log(`My new value is: '${this.value}'`);
    }
};
```