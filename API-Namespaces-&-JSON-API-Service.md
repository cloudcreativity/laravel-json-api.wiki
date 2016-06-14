## API Namespaces

Each JSON API within your application is allocated a namespace. While a lot of applications may only have one
JSON API, this allows applications to have multiple APIs (e.g. `v1`, `v2`) with different settings, routes,
resource schemas, etc.

Your application's JSON APIs are defined in your `json-api` configuration as follows:

``` php
return [
  'namespaces' => [
    'v1' => [
      'url-prefix' => '/api/v1',
      'supported-ext' => null,
    ],
    'v2' => [
      'url-prefix' => '/api/v2',
      'supported-ext' => null
    ],
  ],

  // ...
];
```

This configuration defines two JSON APIs within the application, one called `v1` and the other called `v2`. 

> You'll need to use the namespace with the `json-api` middleware (see chapter on Routing).

## JSON API Service

This package exposes a service that is available either through the `JsonApi` facade, or from the service container using the alias `json-api.service`.

This service has a number of methods:

### `resource()`

Used to register JSON API resource endpoints - see the chapter on Routing.

### `isActive()`

Returns a boolean indicating whether the current request is executing within a JSON API route. This will be `true` if the `json-api` middleware has been executed.

### `api()`

Returns the definition and configuration for the current API namespace that the request relates to. The object returned implements the `CloudCreativity\JsonApi\Contracts\Http\ApiInterface` interface. Refer to that interface for available methods.

> Note that this method will throw an exception if you attempt to get the API instance if JSON API support has not been activated.

### `request()`

Returns the current JSON API request handler (see the chapter on Requests). A request handler will only be available if the request has passed validation.

> Request validation is trigger by injecting a JSON API request object into a controller's constructor. If you need to get the request from the service, you should only do this after you are sure a controller has been constructed. For example, the response factory within this package obtains the request encoding parameters when serialising responses that are returned from controllers.