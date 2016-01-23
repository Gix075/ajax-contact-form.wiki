#Configuration

In order to use **Ajax Contact Form** you had to configure it. This tool needs a two steps configuration: php and javascript.

####WARNING
Both of steps require **Google Recaptcha** public and private keys that you can obtain at [https://www.google.com/recaptcha/intro/index.html](https://www.google.com/recaptcha/intro/index.html)

##PHP Configuration
This is the first configuration step . Open and edit the config file **ajax-contact-form/php/config.php**<br>
All of options are required, but you can use the default value except for:
**$to = "";** and **$secretKey = "yourlongsecretkeyhere";** that require your own unique values such as your *email address* and your *Google ReCaptcha secret key*.

```php
/* Mail Configuration */
/* ******************************* */

$subject = "Mail from your site: "; // This is the prefix of the message subject
$to = ""; // Your email inbox


/* Message Configuration */
/* ******************************* */

$messageTitle ="New Message"; // A title for the message (will be displayed inside the message)
$messageSubTitle = "This is a message from your site"; // A subtitle for the message (will be displayed inside the message)
$messageImage = ""; //Write here a valid url (eg: http://yoursite.com/images/mail-logo.jpg) to show an image inside the message. If you don't want any image just leave this option empty;


/* Message CSS Style */
/* ******************************* */

$text_font_family = "Helvetica,Arial,sans-serif"; // common font family
$text_size = "18px"; // common text font size 
$text_color = "#555"; // common text color 
$title_size = "24px"; // title font size 
$title_color = "#555"; // title color
$subtitle_size = "20px"; // subtitle font size 
$subtitle_color = "#555"; // subtitle color


/* Google ReCaptcha */
/* ******************************* */
$secretKey = "yourlongsecretkeyhere"; // This is your GoogleRecaptcha secret key
$googleServer = "https://www.google.com/recaptcha/api/siteverify"; // Do not edit this value

```

Once you have the php file well configurated you can jump to the next configuration step.

##Javascript Configuration

This is the second configuration step.<br>
Javascript configuration is very easy to do and you can do this step simply creating and object with the configuration parameters as shown below:

``` javascript
var opts = {
    form: "#ajaxContactForm", // contact form id
    formBtn: "#ajaxContactFormBtn", // contact form submit button id
    ws: 'ajax-contact-form/php/ajaxContactForm.php', // php webservice path (relative to the form page)
    showMsg: true, // show success/fail message after message sending
    recaptcha: {
        pubKey: "6LeIdAUTAAAAAMVzPPCeASmJCbOBa2_3wI7J5azz", // Google ReCaptcha public key THIS IS MANDATORY - TOOL WILL NOT WORK WITHOUT THIS PARAMETER !!!!
        element: "ajaxContactForm_recaptcha", // Google ReCaptcha wrapper id
        theme: "dark", // Google ReCaptcha theme
        size: "compact",
        ws: 'ajax-contact-form/php/ajaxContactForm_recaptcha.php' // php webservice path (relative to the form page)
    }
};
```