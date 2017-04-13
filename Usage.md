Follow this steps in order to use **Ajax Contact Form**

## HTML Markup
Place the form markup in your webpage where you want to show the contact form.<br>
You can find anx example of code in **dist/ajax-contact-form/markup/ajax-contact-form_markup.html** 

At now the fields included on markup are:

* Name
* Email
* Email Confirm _(used only for frontend validation)_
* Privacy
* Message
* Attachments

### Frontend Validation
*Ajax Contact Form* provides an already active frontend validation (if you use default markup).
On default markup all fields are required. If you want make some fields not required, just remove the class "validate" from the input tag, but remember that "name", "message" and "email" fields are required by the php script.

### Attachments
*Ajax Contact Form* provides a file upload field used for mail attachments. This field includes a dragable area, a progress bar, a list of loaded file and some messagges such as the max number of file allowed, max size and so on.<br>
For this reason is very important that you use the provided markup.

```html
<!-- Field: Attachments -->
<div class="form-group">
    <label for="acf_attachments">Attachments</label>
    <p>Drag files on the box below or select them from your desktop.</p>
    <div class="form-input-error-msg alert alert-danger">
        <span class="glyphicon glyphicon-exclamation-sign"></span> This field is mandatary
    </div>
    <input type="hidden" class="validate" name="acf_attachments" id="acf_attachments">
    <div class="acf_attachments-dragarea">
        <span class="btn btn-success">Select file</span>
        <input type="file" class="acf-hidden-field" name="files[]" id="acf_attachments_files">
    </div>
    <div class="acf_attachments-sizecontrol">
    </div>
    <ul class="acf_attachments-list">
        <li>
            <div class="acf_attachments-progress">
                <div class="acf_attachments-progbar"></div>
            </div>
        </li>                                
    </ul>
</div>
```