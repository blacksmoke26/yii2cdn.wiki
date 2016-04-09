```php
// Uncomment to set mode as offline
// defined('YII2CDN_OFFLINE') or define('YII2CDN_OFFLINE', true);

// ================== Offline ======================

/** Example 1: (offline) */
if ( !\yii2cdn\Cdn::isOnline() ) {
	// some logic goes here
}

/** Example 2: (offline event) */
\Yii::$app->cdn->whenOffline (function ($cdn) {
	/** @var \yii2cdn\Cdn $cdn */
    // some logic goes here
});

// ================== Online ======================

/** Example 1: (online) */
if ( \yii2cdn\Cdn::isOnline() ) {
	// some logic goes here
}

/** Example 2: (online event) */
\Yii::$app->cdn->whenOnline (function ($cdn) {
	/** @var \yii2cdn\Cdn $cdn */
    // some logic goes here
});
```