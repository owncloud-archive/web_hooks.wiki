# Basic implementation approach

ownCloud will implement a mechanism to allow a publish/subscribe concept for certain events which happen within the ownCloud operation.
The implementation will be based on the open standard pubsubhubbub https://pubsubhubbub.googlecode.com/git/pubsubhubbub-core-0.4.html.
Github's implementation has highly inspiring for this implementation as well: http://developer.github.com/v3/repos/hooks/#pubsubhubbub

The subscriber can differentiate various events using the http-header **X-ownCloud-Event**

# Supported events including data model
## Event: Quota
topic url: owncloud://quota

access: only the admin group can subscribe to this event

topic url: owncloud://quota/:user

access: only the user requested in the topic can subscribe to this event

```json
{
   "user": "123456",
   "totalSpace": "5368709120",
   "usedSpace": "4294967296",
   "usedPercent": "80%",
}
```

Within the ownCloud configuration multiple barriers to trigger that event can be defined

Within the `config.php` add following barriers to trigger a notification when one of these barriers is passed. It's the percentage (0-100) of the quota. In this example a notification is triggered once 90% and once 95% is passed.

```php
$CONFIG = [
    /* ... */
    'webhook_barriers' => [ 90, 95 ],
    /* ... */
];
```

## Event: File and Folder Change
topic url: owncloud://filesystem-change

access: only the admin group can subscribe to this event

topic url: owncloud://filesystem-change/:user

access: only the user requested in the topic can subscribe to this event

```json
{
   "user": "123456",
   "path": "/Pictures/PICT001-jpg",
   "fileId": "12345",
   "action": "new",
   "mimeType": "image/jpeg"
}
```

Additional actions to be used: changed and deleted