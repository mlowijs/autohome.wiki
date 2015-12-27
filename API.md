AutoHome provides a REST API to perform actions.
Routes below are expressed in [Express route syntax](http://expressjs.com/en/guide/routing.html).

## Things

### `PUT /api/:thingId/:value`
Sets the value of the thing with id `thingId` to `value`. Will use the default value parser to determine the correct type.

| Status code | Description |
| ----------- | ----------- |
| 204 | Value was successfully set. |
| 404 | There is no thing with the specified ID. |