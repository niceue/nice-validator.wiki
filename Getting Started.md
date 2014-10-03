## Include niceValidator
First of all, ensure that you had included [jQuery](http://jquery.com/) (1.7+).  
Then you can choose one of the following three ways to include plug-in:  

##### Include directly (Global)
Just add a script, pass a parameter named "local", and the value is your local filename.

```html
<script src="path/to/validator/jquery.validator.js?local=en"></script>
```

#### Included by [RequireJS](http://requirejs.org/) (AMD)
You can only use the local setting file as entry.  
eg. If you use English, and you will use `local/en.js`

```js
requirejs.config({
    paths: {
        validator: 'path/to/validator/local/en'
    }
});
```

#### Included by [Sea.js](http://seajs.org/docs/en.html) (CMD)
You can only use the local setting file as entry.  
eg. If you use Chinese, and you will use `local/zh_CN.js`

```js
seajs.config({
    alias: {
        validator: 'path/to/validator/local/zh_CN.js'
    }
});
```

## Initialization validation
Two ways (JS initialization or DOM bindings), form validation can be achieved:  

#### JS initialization
Example:

```html
<form id="form1" action="register.php">
    <label>Email</label><input type="email" name="email">
    <label>Password</label><input type="password" name="pwd">
</form>
```
Use the follow javascript:
```js
$('#form1').validator({
    fields: {
        'email': 'required;email',
        'pwd': 'required;length(6~16)'
    }
});
```
#### DOM bindings
Example:

```html
<form id="form1" action="register.php">
    <label>Email</label><input type="email" name="email" data-rule="required;email">
    <label>Password</label><input type="password" name="pwd" data-rule="required;length(6~16)">
</form>
```

## Submit form
- If you initialization form validation by DOM bindings (like above example), this will be a native submit (page will reload after the submiting).  
- If you are use `valid` parameter or use `valid.form` event, form will not be submited after the form is valid. you should submit the form by yourself. Use native submit or ajax submit ? Look at your needs. For example:  
```js
$('#form1').validator({
    fields: {
        'email': 'required;email',
        'pwd': 'required;length(6~16)'
    },
    valid: function(form) {
        // do something
        // use native submit or ajax submit, look at your needs.
        form.submit();
    }
});
```
