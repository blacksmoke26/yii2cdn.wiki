## Required Parameters

#### component-id
*`string`*
> An ID of the component, should be unique. A valid name contains [a-z][a-z-0-9]+.
```php
// Example
'font-awesome' => [
    // ...
]
```

#### sections
*`array`*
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

## Optional Properties

#### @src
*`string`*
> URL to source directory. If the component directory is icons/font-awesome under cdn directory, you can set the `@src` property as icons/font-awesome.

> Default is `Cdn`'s `basePath` + `component-id` *(e.g., `/cdn/component-id`)*
```php
// Example
'font-awesome' => [
    // ...
    '@src' => 'icons/font-awesome',
    // ...
]
```

#### @baseUrl
*`string`*
> Base url to the `component`. This will override inside `baseUrl` property of [Cdn](https://github.com/blacksmoke26/yii2cdn/blob/master/src/Cdn.php) component.

> Default is `Cdn`'s `baseUrl` + `component-id` *(e.g., `/cdn/component-id`)*
```php
// Example
'component-id' => [
    // ...
    '@baseUrl' => 'http://domain.com',
    // ...
]
```

#### @offline
*`boolean`*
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

#### @offlineSections
*`array`*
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