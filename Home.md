#Installation

* Download the last stable version from the [releases list](https://github.com/Gix075/ajax-contact-form/releases).<br>
* Unzip package and open **dist/** directory
* Upload the **ajax-contact-form/** dir and the demo files (**ajax-contact-form.html**, **ajax-contact-form.js**, **ajax-contact-form.css**) on your server
* Configure and use (see documentation)

##CSS and Javascript inclusion

You need to include the css style on your webpage.
```html
<link rel="stylesheet" href="ajax-contact-form/css/ajaxContactForm.pack.css">
```

Then include the javascript lib.
```html
<script src="//code.jquery.com/jquery-1.11.3.min.js"></script>
<script src="http://www.google.com/recaptcha/api.js" async defer></script>
<script src="ajax-contact-form/js/ajaxContactForm.pack.min.js"></script>
```

Once ajax-contact-form is installed on your page, you can configure and use it.

## Quick start configuration and usage

Assuming that you leave file and dirs structure as you find inside the *dist/* package dir, you can use default configuration. If you use default configuration you will need to configure only few parameters that need your own univocal data, such as your email address and Google ReCaptcha public and private keys.

### PHP
Open **/dist/ajax-contact-form/php/config.php** and edit the following lines:

```php
$to = "" // place here your e-mail address
$secretKey = "" // place here your private Google ReCaptcha key
```
*For advanced usage see all available PHP options [here](https://github.com/Gix075/ajax-contact-form/wiki/Options)*

### Javascript
Assuming that you are using our demo file **/dist/ajax-contact-form.html** to learn tool usage, open the linked js file **/dist/ajax-contact-form.js** and edit the following lines.

```javascript
var opts = {
    recaptcha: {
        pubKey: "" //place here your public Google ReCaptcha key
    },
    attachments: {
        acceptFileTypes: /(\.|\/)(gif|jpe?g|png|pdf|zip)$/i // modify this regex for allow different file types
    }
}
```
*For advanced usage see all available JS options [here](https://github.com/Gix075/ajax-contact-form/wiki/Options)*

Then, as you can see on */dist/ajax-contact-form.js*, initialize tool with the following lines:


```javascript
$(window).on('load', function() {
    new ajaxContactForm(opts).init();        
});
```


