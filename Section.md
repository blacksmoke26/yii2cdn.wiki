## How to define sections
*`array`*
> A name of the section without `@` char at beginning, should be unique. A valid name contains [a-z][a-z0-9]+.
```php
// Syntax
'component-id' => [
    // ...
    'section1' => [
    	// files here
    	//... 
    ],
    'section2' => [
    	// files here
    	// ....
    ],
    // other sections
]
```

## Optional Properties

#### @attributes
*`array`* Pairs of `key=>value`.
> Define the section attributes.

> Default is `[]`

```php
// Example
'font-awesome' => [
    // ...
    'section1' => [
		'@attributes' => [
            'foo' => 'bar',
        ],
        // ...
    ],
    // ...
]
```


### Functional Attributes

##### noNameInPathUrls
*`boolean`* (Default value: `false`)

> Removes section name from paths and urls.

```php
// Example

'font-awesome' => [
    // ...
    'css' => [
    	// ...
    	'@attributes' => [
        	'noNameInPathUrls'=>false
        ]
    	// ...
    ],
    // ...
],
```

##### How to access attribute?
```php
/** @var \yii2cdn\Section $section */
$section = \Yii::$app->cdn->get('font-awesome')->getSection('css');

// Get attribute value
echo $section->getAttr('attribute');
// output: value

// Update/Set attribute
echo $section->setAttr('attribute', 'value');
// output: value

// Get all the attributes
print_r ( $section->getAttributes() );
```

## Offline sections
> Those section will be skipped when the constant `YII2CDN_OFFLINE` value set to `false`. (see [[Force using offline files]] )

> Please use the [`@offlineSections`](Component#offlinesections) property of the [`Cdn`](https://github.com/blacksmoke26/yii2cdn/blob/master/src/Cdn.php) to define the offline sections:
```php
// Syntax
'component-id' => [
	'@offlineSections' => [
    	'section1',
    ],
    // ...
    'section1' => [
		// ...
    ],
    // another section
    /*'section2' => [
		// ...
    ],*/
]
```