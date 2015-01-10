### `validition`
After verification each time a field would trigger this event, this event need to bind on the form, you can use this event to verify the results of real-time monitoring of the form.  
```js
$("#form").on("validation", function(e, field){
    // if the whole form is valid
    console.log(this.isValid);
    // if the current field is valid
    console.log(field.isValid);
})
```
### `valid.form`
Triggered after the form is valid.  
```js
$('#form').on('valid.form', function(e, form){
    //do something...
});
```
### `invalid.form`
Triggered after the form is invalid.  
```js
$('#form').on('invalid.form', function(e, form, errors){
    //do something...
});
```
### `valid.field`
Triggered after the field is valid. 
```js
$('#username').on('valid.field', function(e, result){
    //do something...
});
```
### `invalid.field`
Triggered after the field is invalid. 
```js
$('#username').on('invalid.field', function(e, result){
    //do something...
});
```
### `valid.rule`
Triggered after the rule is valid.  
```js
$('#username').on('valid.rule', function(e, ruleName){
    if (ruleName === 'remote') {
        //do something...
    }
});
```
### `invalid.rule`
Triggered after the rule is invalid. 
```js
$('#username').on('invalid.rule', function(e, ruleName){
    if (ruleName === 'remote') {
        //do something...
    }
});
```