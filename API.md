AutoHome provides a REST API to perform actions.
Routes are described below as ExpressJS routes.

## Things

### `PUT /:thingId/:value`
Sets the value of the thing with id `thingId` to `value`. Will use the default value parser to determine the correct type.