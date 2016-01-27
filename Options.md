## Javascript Options

The following table contains all javascript options

| Option | Description |
| ------------- | ------------- |
| **form**  | [STRING]<br>**default:** "#ajaxContactForm"<br>*Contact Form DOM id*  |
| **formBtn**  | [STRING]<br>**default:** "#ajaxContactFormBtn"<br>*Contact Form Sumbit DOM id* |
| **ws**  | [STRING]<br>**default:** "ajax-contact-form/php/ajaxContactForm.php"<br>*Mail PHP webservice path (relative to the form page)* |
| **showMsg**  | [BOOL]<br>**default:** true<br>*Shows mail success/fail message* |
| **recaptcha**  | [OBJECT]<br>*Main GoogleReCaptcha option object. This object contains several options about GoogleReCaptcha usage* |
| **recaptcha: {pubKey}**  | [STRING]<br>**default:** ""<br>*Your website GoogleReCaptcha public key* |
| **recaptcha: {element}**  | [STRING]<br>**default:** "ajaxContactForm_recaptcha"<br>*GoogleReCaptcha wrapper DOM id (without #)* |
| **recaptcha: {theme}**  | [STRING]<br>**default:** "light"<br>*GoogleReCaptcha theme* |
| **recaptcha: {ws}**  | [STRING]<br>**default:** "ajax-contact-form/php/ajaxContactForm_recaptcha.php"<br>*GoogleReCaptcha validation PHP webservice path* |
| **attachments**  | [OBJECT]<br>*Main mail attachments options object.* |
| **attachments: {active}**  | [BOOL]<br>**default:** true<br>*Activate/Deactivate mail attachment features* |
| **attachments: {ws}**  | [STRING]<br>**default:** "ajax-contact-form/php/attachments/ajaxContactForm_attachments.php"<br>*Mail attachments PHP webservice path* |
