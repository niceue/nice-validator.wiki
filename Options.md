### debug  `Number | Boolean]`
Whether to enable debug mode, the available values:  
`0` | `false`: Close debugging information  
`1` | `true`:  Enable debug information  
`2`: Enable debug information, and regardless of the form to verify that success would submit the form, to facilitate comparison of the back-end verification


### timely `Number | Boolean`
Whether to enable real-time validation, the available values:  
`0` | `false`: Off the real-time verification, will only be validated when the form is submitted  
`1` | `true`:  ***Default***. Enable real-time validation, field will be validated when focusout  
`2`: Enable real-time validation, validate the field while inputing


### theme `String`
Default: `"default"`  
Theme name, used to set a theme style  


### stopOnError `Boolean`
Default: `false`  
Whether to stop the continued validation when validation error  


### focusInvalid `Boolean`
Default: `true`  
Whether to automatically make the first mistake of the input box to get focus  


### focusCleanup `Boolean`   
Default: `false`  
Whether to clear the message when the input box has focus  


### ignore `jqSelector`
Specify jQuery selector, the selected elements are ignored verified  


### display `display(element)`  
Custom the name to replace the {0} in a message  


### rules `Object`  
Custom rules for the current instance  
```js
$('form').validator({
    rules: {
        //自定义验证函数，具有最大的灵活性，没有什么不能验证
        myRule: function(el, param, field){
            //do something...
        },
        //简单配置正则及错误消息，及其方便
        another: [/^\w*$/, '请输入字母或下划线']
    },
    fields: {
        //调用前面定义的两个规则
        foo: 'required; myRule[param]; another'
    }
});
```


### messages `Object`  
Custom messages for the current instance  
```js
$('form').validator({
    messages: {
        required: "请填写该字段",
        email: "请检查邮箱格式",
    },
    fields: {
        'email': 'required;email;'
    }
});
```


### fields `Object`  

fields[key].**rule** `String`  
Field validation rules, more rules with a semicolon `;` separated, support the use of square brackets `[]` or parentheses `()` the Senate

fields[key].**msg** `String | Object`  

fields[key].**tip** `String`  

fields[key].**ok** `String`  

fields[key].**display** `String | Function`  

fields[key].**msgWrapper** `String`  

fields[key].**msgMaker** `Function`  

fields[key].**msgClass** `String`  

fields[key].**msgStyle** `String`  

fields[key].**dataFilter** `Function`  

fields[key].**valid** `Function`  

fields[key].**invalid** `Function`  

fields[key].**must** `Boolean`  

fields[key].**timely** `Number | Boolean`  

fields[key].**target** `String`  


### beforeSubmit `beforeSubmit(form)` 


### dataFilter `dataFilter(data)` 


### valid `valid(form)` 


### invalid `invalid(form, errors)` 

Theme Options

### defaultMsg `String` 
Default: `"{0} is not valid."`

### loadingMsg `String` 
Default: `"Validating..."`

### showOk `String | Boolean` 
Default: `true`

### validClass `String` 
Default: `"n-valid"`

### invalidClass `String` 
Default: `"n-invalid"`

### formClass `String` 
Default: `""`

### msgClass `String` 
Default: `""`

### msgStyle `String` 
Default: `""`

### msgWrapper `String` 
Default: `"span"`

### msgMaker `msgMaker(obj)` 
Default: internal

### msgIcon `String` 
Default: `"<span class="n-icon"></span>"`

### msgShow `msgShow($msgbox, type)` 
Default: null

### msgHide `msgHide($msgbox, type)` 
Default: null