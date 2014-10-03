## Include Resources
First of all, ensure that you had included [jQuery](http://jquery.com/) (1.7+).  
Then you can choose one of the following three ways to include plug-in:  

####1. Include directly (Global)
Just add a script, pass a parameter named "local", and the value is your local filename.
```html
<script src="path/to/validator/jquery.validator.js?local=en"></script>
```

####2. Included by [RequireJS](http://requirejs.org/) (AMD)
You can only use the local setting file as entry.  
eg. If you use English, and you will use `local/en.js`
```js
requirejs.config({
    paths: {
        validator: 'path/to/validator/local/en'
    }
});
```

####3. Included by [Sea.js](http://seajs.org/docs/en.html) (CMD)
You can only use the local setting file as entry.  
eg. If you use English, and you will use `local/zh_CN.js`
```js
seajs.config({
    alias: {
        validator: 'path/to/validator/local/zh_CN.js'
    }
});
```

## Usage
Two ways (JS initialization or DOM bindings), form validation can be achieved:  

####1. JS initialization
Example:

```html
<form id="form1">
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
####2. DOM bindings
Example:

```html
<form id="form1">
    <label>Email</label><input type="email" name="email" data-rule="required;email">
    <label>Password</label><input type="password" name="pwd" data-rule="required;length(6~16)">
</form>
```