# Messages Backup System

From version 1.10.0 **ajaxContactForm** provides a new **backup system** for save a copy of all messages sent by form.
Backup system saves a json copy of the message (with all data) and a copy of all mail attachment files, that you can access by a very simple admin panel.

### Warnings

* *Backup System* is under developing and is at beta version, use at your own risk!
* *Backup System* is not hard protected against unauthorized intrusions.
* For your users privacy, you need to protect json and attachments files backup dir using an .htaccess files. You can find a sample file (called *htaccess.txt*) on backup file dir.

### Activate Backups

Edit ajax-contact-form/php/config.php and configure the following parameters:

```php
$backup_system_active = true;
$backup_encrypt_key = "123456789"; // THIS VALUE MUST BE CHANGED WITH YOUR OWN!
$backup_encrypt_iv = "987654321"; // THIS VALUE MUST BE CHANGED WITH YOUR OWN!
```

### Admin Panel

Open the following url by browser and insert your $backup_encrypt_key on the login panel.

*http://[yoursitename.com/and/path/to]/ajax-contact-form/php/acf-backups.php*
