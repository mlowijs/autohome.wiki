## Type
"http"

## Properties
| Name | Description |
| ---- | ----------- |
| direction | The direction of value flow. Only "in" is supported. |
| interval | Interval (in seconds) between HTTP GET calls to the specified URL. |
| transform | Function to call which will transform the data returned from calling the URL to the value to set on the thing. Only argument is `data`.  |
| url | The URL to call to get the data from. |