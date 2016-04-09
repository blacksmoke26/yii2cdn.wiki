## How to enable:

1. Open `@app/config/cdn-config.php` file into code editor.
2. Add the following lines to enable caching:

```php
return [
	'component-id' => [
		// ...
        'enableCaching' => true,
		'cacheKey' => '...', // Place your unique cache key here
        // ...
	]
];
```

## How to clear:


```php
// It will clear the cache and rebuild the list.
\Yii::$app()->cdn->refresh();
```