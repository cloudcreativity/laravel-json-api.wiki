To register only some of these, use the `only` or `except` options with the relationship. E.g.

```php
JsonApi::api('default', ['as' => 'api.'], function ($api, $router) {
    $api->resource('posts', [
        'has-one' => [
            'author' => ['only' => ['related', 'read']]
        ],
        'has-many' => [
            'comments', 
            'likes' => ['except' => 'replace'],
        ],
    ]);
});
```