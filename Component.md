## Required Parameters

*string* `component-id`
> An ID of the component, should be unique. A valid name contains [a-zA-Z_][a-zA-Z-_0-9]+.
```php
// Example
'font-awesome' => [
    // ...
]
```

*array* `sections`
> Either `js` or `css` or whatever text given will be considered as component section.
```php
// Example
'component-id' => [
    // ...
    'css' => [
		// ...
    ],
    // another section
    /*'js' => [
		// ...
    ],*/
]
```

## @ Properties *(Optional)*

*optional* *string* `@src`
> URL to source directory. If the component directory is icons/font-awesome under cdn directory, you can set the `@src` property as icons/font-awesome.

> Default is `Cdn`'s `basePath` + `component-id`
```php
// Example
'font-awesome' => [
    // ...
    '@src' => 'icons/font-awesome',
    // ...
]
```

*optional* *string* `@baseUrl`
> Base url to the `component`. This will override inside `baseUrl` property of [Cdn](https://github.com/blacksmoke26/yii2cdn/blob/master/src/Cdn.php) component.

> Default is `Cdn`'s `baseUrl` + `component-id`
```php
// Example
'component-id' => [
    // ...
    '@baseUrl' => 'http://domain.com',
    // ...
]
```

*optional* *boolean* `@offline`
> Use this component as offline. Setting `true` will skip the component when `YII2CDN_OFFLINE` is false.

> Default is `false`
```php
// Example
'component-id' => [
    // ...
    '@offline' => true,
    // ...
]
```

*optional* *array* `@offlineSections`
> IDs of the sections consider as offline.

> Default is `[]`
```php
// Example
'component-id' => [
    // ...
    '@offlineSections' => ['css', 'js'],
    // ...
]
```