1. The following API description, using the `$form` refers to form elements jQuery object, specifically based on your actual usage scenarios to determine.  
2. All methods use `validator()` to a proxy method call, which returns the values ​​are jQuery wrapper object, you can continue the chain calls.

## Plugin Methods

### `$form`.validator( options )

Initialization form validation.

`@param` {*Object*} options  
`@return`{*jqObject*}  
`@example`  
```js
$('#form1').validator({
    rules: {
        username: function(element, params){
            return this.test(element, 'email')
				|| this.test(element, 'mobile')
				|| 'You can enter user name or phone number';
        }
    },
    messages: {
        required: "Please fill {0}",
        email: "E-mail address is not valid"
    },
    fields: {
        username: 'required; username;',
        password: 'required; length[6~16]',
        email: 'email;'
    },
    valid: function(form){
        $.ajax({
            url: "result.php",
            data: $(form).serialize(),
            success: function(d){
                //do something
            }
        });
    }
});
```


### `$form`.validator( validCallback )

Same as:  
```js
$('#form1').validator({
	valid: validCallback
});
```