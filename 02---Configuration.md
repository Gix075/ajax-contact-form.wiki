In order to use **Ajax Contact Form** you had to configure it. This tool needs a two steps configuration: php and javascript.

#### WARNING
Both of steps require **Google Recaptcha** public and private keys that you can obtain at [https://www.google.com/recaptcha/intro/index.html](https://www.google.com/recaptcha/intro/index.html)

## PHP Configuration
This is the first configuration step . Open and edit the config file **ajax-contact-form/php/config.php**<br>
All of options are required, but you can use the default value except for:
**$to = "";** and **$secretKey = "yourlongsecretkeyhere";** that require your own unique values such as your *email address* and your *Google ReCaptcha secret key*.

```php
/* Mail Configuration */
/* ******************************* */
$subject = "Mail from your site: "; // This is the prefix of the message subject
$to = ""; // Your email inbox
$cc = ""; // Add one or more email addresses (comma separated) as CC.
$bcc = ""; // Add one or more email addresses (comma separated) as BCC.
$from_email = ""; // Your sender email address
$from_name = ""; // Your sender name
/* 
    -------------------------------------------------------------------------------------------
    Note:
        "$from_email" and "$from_name" are optional, but
        without this parameters your message can be handled 
        as spam from your client.
        Use the real email address that will used to send the message from your server!
        Remember that the email message will have the user email address as reply address.
    -------------------------------------------------------------------------------------------    
*/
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
$secretKey = "yourlongsecretkeyhere";
$googleServer = "https://www.google.com/recaptcha/api/siteverify";
/* SMTP Configuration (Optional) */
/* ******************************* */
// The followinf options will be used to send mail message via SMTP
// To use this feature you need a valid SMTP server url with valid username and passwords
$smtp = false; // enable/disable smtp support
$smtp_auth = true; // enable/disable smtp authentication
$smtp_host = ""; // your smtp server url (example: mail.yourdomain.com)
$smtp_port = 25; // Your smtp port
$smtp_username = ""; // smtp username
$smtp_password = ""; // smtp password

```

Once you have the php file well configurated you can jump to the next configuration step.

##Javascript Configuration

This is the second configuration step.<br>
Javascript configuration is very easy to do and you can do this step simply creating and object with the configuration parameters as shown below:

``` javascript
// AjaxContactForm Parameters
// ================================
var opts = {
    form: "#ajaxContactForm",
    formBtn: "#ajaxContactFormBtn",
    ws: 'ajax-contact-form/php/ajaxContactForm.php',
    showMsg: true,
    onSuccess: null,
    onError: null,
    recaptcha: {
        pubKey: "YouRGooGLEreCapTcHAapIKeyPublicKey",
        element: "ajaxContactForm_recaptcha",
        theme: "light",
        ws: 'ajax-contact-form/php/ajaxContactForm_recaptcha.php'
    },
    attachments: {
        allowed: true,
        ws: 'ajax-contact-form/php/attachments/ajaxContactForm_attachments.php',
        acceptFileTypes: /(\.|\/)(gif|jpe?g|png|pdf|zip)$/i,
        maxFileSize: 20971520,
        maxTotalSize: 20971520,
        maxFiles: 10,
        cleanAfterMinutes: 20
    },
    messages: {
        attachments: {
            clean: 'TIMEOUT - Your file was removed, please upload it again!',
            fileRemoved: 'File removed!',
            errors: {
                uploadFailed: 'Upload failed!',
                maxNumberOfFiles: 'Sorry, maximum number of files exceeded',
                maxFileSize: 'Sorry, file too large!',
                maxTotalSize: 'Sorry the attachment size amount exceeds the maximum quota!',
                timeout: 'TIMEOUT - Your file was removed, please upload it again!',
                fileType: 'File type not allowed!'
            }
        }
    },
    debug: true
};
```