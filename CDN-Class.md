## Cdn API docs

### How to access ?
```php
/** @var \yii2cdn\Cdn $cdn */
$cdn = \Yii::$app->cdn;
```

## Useful Methods:

### get(string $id, [bool $throwException = true])
Type: `\yii2cdn\Component`

Get a component by ID.

```php
/** @var \yii2cdn\Component $component */
$component = $cdn->get('font-awesome');
```

### exists(string $id, [bool $throwException = true])
Type: `boolean`

Check that component exists.

```php
// false to disable throwing exception
var_dump( $cdn->exists('font-awesome', false) );
// Output: bool(true)
```


### getPath([string|array $str = null])
Type: `string` | `array`

Get the base path of CDN direcory.

#### 1. Path only.
```php
echo $cdn->getPath();
// Output: /var/www/html/cdn
```
#### 2. Append path with filename.

```php
echo $cdn->getPath('js/bundle.min.js');
// Output: /var/www/html/cdn/js/bundle.min.js
```

#### 3. Append path with multiple filename.

```php
\yii\helpers\VarDumper::dump( $cdn->getPath([
	'bundles/all.min.js',
    'bundles/all.min.css',
]), 10, true );
// Output:
/*
[
  0 => '/var/www/html/cdn/bundle/all.min.js'
  1 => '/var/www/html/cdn/bundle/all.min.css'
]
*/
```

### getSectionByRoot(string $root, [bool $throwException = true])
Type: `\yii2cdn\Section`

Get a component section by root.

```php
//root = component-id/section-id
/** @var \yii2cdn\Section $section */
$section = $cdn->getFileByRoot('font-awesome/css');
```

### getFileByRoot(string $root, [bool $asUrl = false], [bool $throwException = true])
Type: `\yii2cdn\File` | `string`

Get a component section's file by root.

#### 1. File object.
```php
//root = component-id/section-id/file-id
/** @var \yii2cdn\File $file */
$file = $cdn->getFileByRoot('font-awesome/css/core');
```

#### 2. File url only.
```php
echo $cdn->getFileByRoot('font-awesome/css/core', true);
// Output: ../cdn/font-awesome/css/font-awesome.min.css
```

### refresh()
Type: `void`

Clears the cdn cache and repopulate components.

```php
$cdn->refresh();
```