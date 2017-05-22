## Generating an API

To generate your first API in your application:

```bash
$ php artisan make:json-api
```

This uses the name `default` for your API and generates a config file called `json-api-default.php`.

### Multiple APIs

If your application has multiple APIs - e.g. if you've version controlled a public API - you must generate a config file for each API. For example:

```bash
$ php artisan make:json-api v1
```

Will create the `json-api-v1.php` file.

## Defining Resources

Your API must be configured to understand how a JSON API resource type maps to a PHP class within your application. This is defined in the `resources` setting in the API's configuration file.

For example, if your application had two Eloquent models - `Post` and `Comment` - your resource configuration would be:

```php
// config/json-api-default.php
// ...
'resource' => [
  'posts' => \App\Post::class,
  'comments' => \App\Comment::class,
]
```

## Other Configuration Settings

The generated API configuration file contains descriptions of each setting. The wiki will cover these settings in the relevant chapter.