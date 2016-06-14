## Route Groups

To define JSON API endpoints, the JSON API middleware must be used with the namespace of the defined JSON API.
For example:

``` php
Route::group(['middleware' => 'json-api:v1'], function () {
  // define routes for your v1 JSON API here.
});
```

If every route in your application is a JSON API route, you can install the middleware globally on your HTTP Kernel.

> The `json-api` middleware cannot be used as controller middleware because it needs to do its work before
a JSON API request object is created. Normally your controller will have the JSON API request object injected
into its constructor. (Refer to the chapter on controllers.)

### Resource Endpoints

The JSON API spec defines the endpoints that should exist for each resource type, and the HTTP methods that
relate to these. Defining resource object endpoints is as easy as:

``` php
Route::group(['middleware' => 'json-api:v1'], function () {
    JsonApi::resource('posts', 'Api\PostsController');
    JsonApi::resource('comments', 'Api\CommentsController');
});
```

> If you are not using the facade, your will need to get the `json-api.service` from the service container.
Call the `resource()` method with the same arguments as shown above.

### URLs and Controller Methods

Per resource type, the following endpoints will be registered (using the `posts` resource type in the example above):

| URL | Controller Method |
| :-- | :---------------- |
| `GET /posts` | `index()` |
| `POST /posts` | `create()` |
| `GET /posts/{resource_id}` | `read($resourceId)` |
| `PATCH /posts/{resource_id}` | `update($resourceId)` |
| `DELETE /posts/{resource_id}` | `delete($resourceId)` |
| `GET /posts/{resource_id}/{relationship_name}` | `readRelatedResource($resourceId, $relationshipName)` |
| `GET /posts/{resource_id}/relationships/{relationship_name}` | `readRelationship($resourceId, $relationshipName)` |
| `PATCH /posts/{resource_id}/relationships/{relationship_name}` | `replaceRelationship($resourceId, $relationshipName)` |
| `POST /posts/{resource_id}/relationships/{relationship_name}` | `addToRelationship($resourceId, $relationshipName)` |
| `DELETE /posts/{resource_id}/relationships/{relationship_name}` | `removeFromRelationship($resourceId, $relationshipName)` |

You do not need to implement all of these methods if you are extending your controller from
`CloudCreativity\LaravelJsonApi\Http\Controllers\JsonApiController`. That controller sends a `501 Not Implemented`
response by default for all methods, so you just need to overload the methods that you want to implement.

> The `relationship_name` parameter is validated via JSON-API request objects. See the chapter titled on Requests
for details.

### Route Names

Per resource type, the following route names are registered (using the `posts` resource type as an example):

| URL | Route Name |
| :-- | :-- |
| `/posts` | `posts.index` |
| `/posts/{resource_id}` | `posts.resource` |
| `/posts/{resource_id}/{relationship_name}` | `posts.related` |
| `/posts/{resource_id}/relationships/{relationship_name}` | `posts.relationships` |

Remember that if your route group has a name prefix, then the route names in the table above will be prefixed. For
example:

``` php
Route::group([
  'middleware' => 'json-api:v1',
  'as' => 'api-v1::',
], function () {
    JsonApi::resource('posts', 'Api\PostsController');
});
```

The `/posts` URL will have this route name: `api-v1::posts.index`

## Generating Links

You can use the above route names to generate [JSON API link](http://jsonapi.org/format/#document-links) by using our
`CloudCreativity\LaravelJsonApi\Document\GeneratesLinks` trait, which adds the `linkTo()` helper to your class.

``` php

/** @var Neomerx\JsonApi\Contracts\Document\LinkInterface $link */
$link = $this->linkTo()->index('api-v1::posts');
$link = $this->linkTo()->resource('api-v1::posts', '1');
$link = $this->linkTo()->relatedResource('api-v1::posts', '1', 'author');
$link = $this->linkTo()->relationship('api-v1::posts', '1', 'author');
```

All these methods accept two optional arguments. The first is additional route/query parameters, and the second
is `meta` to attach to the generated link object. For example:

``` php
$link = $this->linkTo()->index(
  'api-v1::posts',
  // query parameters
  ['page' => ['number' => 1]],
  // meta
  ['foo' => 'bar']
);
```
