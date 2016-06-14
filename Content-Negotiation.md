## Content Negotiation

The JSON API spec defines [content negotiation](http://jsonapi.org/format/#content-negotiation) that must occur
between the client and the server. This is all handled by the `json-api` middleware and implemented via a
*codec matcher* that is defined in your `json-api` config.

> The codec matcher is provided from the `neomerx/json-api` dependency and defined in the following interface:
`Neomerx\JsonApi\Contracts\Codec\CodecMatcherInterface`

### Configuration

Content negotiation is configurable under the `codec-matcher` key in the `json-api.php` config file.

For example:

``` php

return [

  // ...

  'codec-matcher' => [
      'encoders' => [
          'application/vnd.api+json',
          'text/plain' => JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES,
      ],
      'decoders' => [
          'application/vnd.api+json',
      ],
  ],

  // ...
];
```

> Loading of codec-matchers from configuration arrays is provided from the `cloudcreativty/json-api`
dependency and defined in the following interface:
`CloudCreativity\JsonApi\Contracts\Repositories\CodecMatcherRepositoryInterface`

#### `codec-matcher.encoders`

In the example, the config tells the codec matcher that the `application/vnd.api+json` and
`text/plain` are valid `Accept` headers, along with how to encode responses for each type. If the client sends an `Accept` media type that is not recognised, a `406 Not Acceptable` response will be sent.

> The options for how to encode responses for each media type are the same as the options for PHP's `json_encode()`
function.

#### `codec-matcher.decoders`

In the example, the config tells the codec matcher that the `application/vnd.api+json` is the only acceptable
`Content-Type` that a client can submit. If a different media type is received, a `415 Unsupported Media Type`
response will be sent.
