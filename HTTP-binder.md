This binding requires that you define either the `getOptions()` function or the `method` and `url` properties.

## Direction: in
| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| direction | string | yes | `"in"` periodically does an HTTP request and sets the response on the thing. |
| getOptions | function | yes | Get an options object to give to request. |
| initialize | boolean | no | Set to `true` to set the value immediately, without waiting for the interval to elapse. |
| interval | float | yes | Interval (in seconds) between HTTP GET calls to the specified URL. |
| method | string | yes | The HTTP method (GET, POST...) to use for the request. |
| transform | `function(data: string): string` | no | Transforms the HTTP response to the value to set on the thing.  |
| type | string | yes | Must be `"http"`. |
| url | string | yes | The URL to call to get the data from. |

## Direction: out
| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| direction | string | yes | `"out"` does an HTTP request when a value is pushed. |
| getOptions | function | yes | Get an options object to give to request. |
| method | string | yes | The HTTP method (GET, POST...) to use for the request. |
| type | string | yes | Must be `"http"`. |
| url | string | yes | The URL to call. |