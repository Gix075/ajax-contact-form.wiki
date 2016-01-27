## Javascript Options

The following table contains all javascript options

| Option | Description |
| ------------- | ------------- |
| **form**  | [STRING]<br>**default:** `"#ajaxContactForm"`<br>*Contact Form DOM id*  |
| **formBtn**  | [STRING]<br>**default:** `"#ajaxContactFormBtn"`<br>*Contact Form Sumbit DOM id* |
| **ws**  | [STRING]<br>**default:** `"ajax-contact-form/php/ajaxContactForm.php"`<br>*Mail PHP webservice path (relative to the form page)* |
| **showMsg**  | [BOOL]<br>**default:** `true`<br>*Shows mail success/fail message* |
| **recaptcha**  | [OBJECT]<br>*Main GoogleReCaptcha option object. This object contains several options about GoogleReCaptcha usage* |
| **recaptcha: {pubKey}**  | [STRING]<br>**default:** `""`<br>*Your website GoogleReCaptcha public key* |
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