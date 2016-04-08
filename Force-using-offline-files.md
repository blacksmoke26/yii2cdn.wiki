```php
/*
  > TRUE will include all of the offline config-files/components/sections/files
     and @cdn tags will be skipped.

  > FALSE will skip all of the offline config-files/components/sections/files
     and will use @cdn.
*/
define('YII2CDN_OFFLINE', true);

$cdn->get('font-awesome')->register();
```