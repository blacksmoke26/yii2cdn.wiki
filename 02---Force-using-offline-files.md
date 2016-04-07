```php
/*
  Uncomment this line if you are in development environment
  This line force to use offline files url
  > TRUE will include all of the offline config-files/components/sections/files
     and will be skipped @cdn tags
  > FALSE will skip all of the offline config-files/components/sections/files
     and will use @cdn tags
*/
define('YII2CDN_OFFLINE', true);

$cdn->get('font-awesome')->register();
```