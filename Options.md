## Javascript Options

The following table contains all javascript options

| Option | Description |
| ------------- | ------------- |
| **form**  | [STRING]<br>**default:** `"#ajaxContactForm"`<br>*Contact Form DOM id*  |
| **formBtn**  | [STRING]<br>**default:** `"#ajaxContactFormBtn"`<br>*Contact Form Sumbit DOM id* |
| **ws**  | [STRING]<br>**default:** `"ajax-contact-form/php/ajaxContactForm.php"`<br>*Mail PHP webservice path (relative to the form page)* |
| **showMsg**  | [BOOL]<br>**default:** `true`<br>*Shows mail success/fail message* |
| **onSuccess**  | [FUNCTION]<br>**default:** `null`<br>*Callback function launched on email message success* |
| **onError**  | [FUNCTION]<br>**default:** `null`<br>*Callback function launched on email message error* |
| **recaptcha**  | [OBJECT]<br>*Main GoogleReCaptcha option object. This object contains several options about GoogleReCaptcha usage* |
| **recaptcha: {disabled}**  | [BOOL]<br>**default:** `false`<br>*Set it on `true` if you want disable Google ReCaptcha Protection. Remember that without recaptcha your form will be more insicure!<br>(This option is available only at version 1.9.0 or superior)* |
| **recaptcha: {pubKey}**  | [STRING]<br>**default:** `""`<br>*Your website GoogleReCaptcha public key<br>Without this value contact form will not work!* |
| **recaptcha: {element}**  | [STRING]<br>**default:** `"ajaxContactForm_recaptcha"`<br>*GoogleReCaptcha wrapper DOM id (without #)* |
| **recaptcha: {theme}**  | [STRING]<br>**default:** `"light"`<br>*GoogleReCaptcha theme* |
| **recaptcha: {ws}**  | [STRING]<br>**default:** `"ajax-contact-form/php/ajaxContactForm_recaptcha.php"`<br>*GoogleReCaptcha validation PHP webservice path* |
| **attachments**  | [OBJECT]<br>*Main mail attachments options object.* |
| **attachments: {active}**  | [BOOL]<br>**default:** `true`<br>*Activate/Deactivate mail attachment features* |
| **attachments: {ws}**  | [STRING]<br>**default:** `"ajax-contact-form/php/attachments/ajaxContactForm_attachments.php"`<br>*Mail attachments PHP webservice path* |
| **attachments: {acceptFileTypes}**  | [REGEX]<br>**default:** `/(\.|\/)(gif|jpe?g|png|pdf|zip)$/i`<br>*File types allowed. This is a regular expression* |
| **attachments: {maxFileSize}**  | [INT]<br>**default:** `20971520`<br>*Single file size limit. Default is 20MB. -1 remove all limits* |
| **attachments: {maxTotalSize}**  | [INT]<br>**default:** `20971520`<br>*Total size limit. Default is 20MB. -1 remove all limits* |
| **attachments: {maxFiles}**  | [INT]<br>**default:** `15`<br>*Max number of files. -1 remove all limits* |
| **attachments: {cleanAfterMinutes}**  | [INT]<br>**default:** `20`<br>*Minuts after file uploaded will be expired and removed from server* |


## PHP Options

The following table contains all php options contained on php/config.php<br>
PHP options are divede in different groups:
* Mail configuration
* Mail Message configuration
* Mail Message CSS Style configuration
* Google ReCaptcha
* SMTP 

| Option | Description |
| ------------- | ------------- |
| **$to**  | [STRING]<br>**default:** `""`<br>*The email address where the message will be sent*  |
| **$cc**  | [STRING]<br>**default:** `""`<br>*Additional email addresses (comma separated) CC*  |
| **$bcc**  | [STRING]<br>**default:** `""`<br>*Additional email addresses (comma separated) BCC*  |
| **$from_email**  | [STRING]<br>**default:** `""`<br>*The email address that will be used as sender address.*  |
| **$from_name**  | [STRING]<br>**default:** `""`<br>*The name that will be used as sender name.*  |
| **$subject**  | [STRING]<br>**default:** `"Mail from your site: "`<br>*This is the mail subject prefix*  |
| **$messageTitle**  | [STRING]<br>**default:** `"New Message"`<br>*This is the message title that will be showed inside the mail message*  |
| **$messageSubTitle**  | [STRING]<br>**default:** `"This is a message from your site"`<br>*This is the message subtitle that will be showed inside the mail message*  |
| **$messageImage**  | [STRING]<br>**default:** `""`<br>*This is the image (your logo?) that will be showed inside the mail message (must be a valid URL)*  |
| **$text_font_family**  | [STRING]<br>**default:** `"Helvetica,Arial,sans-serif"`<br>*Mail message CSS Style*  |
| **$text_size**  | [STRING]<br>**default:** `"18px"`<br>*Mail message CSS Style*  |
| **$text_color**  | [STRING]<br>**default:** `"#555"`<br>*Mail message CSS Style*  |
| **$title_size**  | [STRING]<br>**default:** `"24px"`<br>*Mail message CSS Style*  |
| **$title_color**  | [STRING]<br>**default:** `"#555"`<br>*Mail message CSS Style*  |
| **$subtitle_size**  | [STRING]<br>**default:** `"20px"`<br>*Mail message CSS Style*  |
| **$subtitle_color**  | [STRING]<br>**default:** `"#555"`<br>*Mail message CSS Style*  |
| **$secretKey**  | [STRING]<br>**default:** `"yourlongsecretkeyhere"`<br>*Your Google ReCaptcha secret key<br>Without this value contact form will not work*  |
| **$googleServer**  | [STRING]<br>**default:** `"https://www.google.com/recaptcha/api/siteverify"`<br>*Google ReCaptcha validation webservice url*  |
| **$smtp**  | [STRING]<br>**default:** `false`<br>*Enable/Disable SMTP support*  |
| **$smtp_auth**  | [STRING]<br>**default:** `true`<br>*Enable/Disable SMTP authentication*  |
| **$smtp_host**  | [STRING]<br>**default:** `""`<br>*Your SMTP server url (example: mail.yourdomain.com)*  |
| **$smtp_port**  | [STRING]<br>**default:** `25`<br>*Your SMTP server port*  |
| **$smtp_username**  | [STRING]<br>**default:** `""`<br>*SMTP username*  |
| **$smtp_password**  | [STRING]<br>**default:** `""`<br>*SMTP password*  |
