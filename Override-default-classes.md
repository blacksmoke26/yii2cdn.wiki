**Info:** This tutorial will demonstrate how to override default yii2cdn core classes.

#### Default core classes (in `\yii2cdn\Cdn`)
1. ##### Component class
 * Cdn property: `$componentClass`
 * Default class: `\yii2cdn\Component`
 
 * ```php
 /** @var \yii2cdn\Component $component */
 $component = \Yii::$app->cdn->get('component-id');
 ```
 
2. ##### Component's section class
 * Cdn property: `$sectionClass`
 * Default class: `\yii2cdn\Section`
 
 * ```php
/** @var \yii2cdn\Section $section */
$section = $component->getSection('section-id');
```

3. ##### Component section's File class
 * Cdn property: `$fileClass`
 * Default class: `\yii2cdn\File`
 
 * ```php
/** @var \yii2cdn\File $file */
$file = $section->getFile('file-id');
```

4. ##### CDN Configuration parser class
 * Cdn property: `$configParserClass`
 * Default class: `\yii2cdn\ConfigParser`

5. ##### CDN Configuration File Class
 * Cdn property: `$configFileClass`
 * Default class: `\yii2cdn\ConfigFile`

6. ##### CDN configuration loader class
 * Cdn property: `$configLoaderClass`
 * Default class: `\yii2cdn\ConfigLoader`

#### Extandable Class
 1. Create a file `Component.php` under /common/yii2cdn/ directrory
 2. Add the following code:

```php
namespace common/yii2cdn;

class Component extends \yii2cdn\Component {
 // Add your logic, override methods here...
}
```

#### In `config/main.php` File
---------------------
1. Open `@app/config/main.php` in your code editor.
2. Add a new propery `componentClass` in the `cdn` component like following code:


```php
// ...
'components' => [
	// ...
	'cdn' => [
		'class' => '\yii2cdn\Cdn',
        // Extended component class
		'componentClass' => '\common\yii2cdn\Component',
        // ...
	],
  // ...
],
// ...
```