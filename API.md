AutoHome provides a REST API to perform actions.
Routes are described below as ExpressJS routes.

## Things

### `PUT /:thingId/:value`
Sets the value of the thing with id `thingId` to `value`. Will use the default value parser to determine the correct type.

| Status code | Description |
| ----------- | ----------- |
| 200 | Value was successfully set. |
| 404 | There is no thing with the specified ID. |