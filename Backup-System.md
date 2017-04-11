# Messages Backup System

From version 1.10.0 **ajaxContactForm** provides a new **backup system** for save a copy of all messages sent by form.
Backup system saves a json copy of the message (with all data) and a copy of all mail attachment files, that you can access by a very simple admin panel.

### Warnings

* *Backup System* is under developing and is at beta version, use at your own risk!
* *Backup System* is not hard protected against unauthorized intrusions.
* For your users privacy, you need to protect json and attachments files backup dir using an .htaccess files. You can find a sample file (called *htaccess.txt*) on backup file dir.