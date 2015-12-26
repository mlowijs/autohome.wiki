## Properties
| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| interval | float | yes | Interval (in seconds) between HTTP GET calls to the specified URL. |
| transform | function | no | Function to call which will transform the data returned from calling the URL to the value to set on the thing. Only argument is `data`.  |
| type | string | required | Value must be "http". |
| url | string | yes | The URL to call to get the data from. |