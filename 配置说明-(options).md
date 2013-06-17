**debug** `{Number | Boolean}`  
默认：0  
是否启用调试模式，可用值:
  * 0 || false: 关闭调试信息</li>
  * 1 || true: 启用调试信息</li>
  * 2: 启用调试信息，并且不论表单是否验证成功都提交表单，便于对比后端的验证</li>

***

**timely** `{Number | Boolean}`  
默认：2  
是否启用实时验证，可用值:  

  * 0 || false: 关闭实时验证，将只在提交表单的时候进行验证</li>
  * 1 || true: 启用实时验证，在字段失去焦点后验证该字段</li>
  * 2: 启用实时验证，在输入的同时验证该字段</li>

***

**stopOnError** `{Boolean}`  
默认：false  
是否在验证出错时停止继续验证  

***

**showError** `{Number | Boolean | jqSelector}`  
默认：true  
控制是否显示错误消息，以及显示的位置，可用值：

  * 0 || false: 关闭错误消息</li>
  * 1 || true: 启用错误消息</li>
  * jqSelector: 启用错误消息，并且全部消息显示在jqSelector的位置</li>

***

**ignore** `{jqSelector}`  
指定需要忽略验证的元素的jQuery选择器，Example:   
```js
$('form').validator({
    ignore: ':hidden'
});
```

***

**rules** `{Object}`  
自定义用于当前实例的规则，Example:   
```js
$('form').validator({
    rules: {
        myRule: function(el, field, param){
            //do something...
        },
        another: [/^\w* $/, '请输入字母或下划线']
    },
    fields: {
        'foo': required;myRule[param];another'
    }
});
```

***

**messages** `{Object}`  
自定义用于当前实例的消息，Example:  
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

***

**fields** `{Object}`  
待验证的字段集合，键为字段的name值或者"#"+字段id。有两种用法：  
  1. 快捷字符串传参："name": "fieldLabel:rule1;rule2;rule3..."，其中fieldLabel可选，用于替换错误消息中的字段名字   
  2. 对象传参:  
```js
fields: {
    "name": {
        rule: "fieldLabel:rule1;rule2;rule3...",
        msg: {
            rule1: "",
            rule2: "",
            rule3: "",
            ...
        },
        tip: "",
        ok: "",
        timely: false,
        target: ""
    }
}
```

  * fields[name].rule <em>{String}</em>
       字段的验证规则，多个规则用分号（;）分隔，支持使用方括号（[ ]）或者圆括号（( )）传参。<a href="#plugin_rule">查看内置规则</a> 
  * fields[name].msg <em>{Object}</em>
        自定义字段中每个规则的错误消息
  * fields[name].tip <em>{String}</em>
        自定义获得焦点时的友好提示信息
  * fields[name].ok <em>{String}</em>
        自定义字段验证成功后显示的消息
  * fields[name].timely <em>{Boolean}</em>
        是否启用实时验证，默认值继承自options的timely参数
  * fields[name].target <em>{jqSelector}</em>
        验证当前字段，但是实际上在target的元素上提示错误消息，  
        如果目标元素是消息的容器，即有className:"msg-box"，那么依据消息容器的配置来显示；  
        其他情况下都是以target元素为基准点，插入一条消息
        

***

**valid(form)** `{Function}`  
表单验证成功后的回调，有一个参数：当前表单对象，支持事件绑定

***

**invalid(form)** `{Function}`  
表单验证失败后的回调，有一个参数：当前表单对象，支持事件绑定
**debug** `{Number | Boolean}`  
默认：0  
是否启用调试模式，可用值:
  * 0 || false: 关闭调试信息</li>
  * 1 || true: 启用调试信息</li>
  * 2: 启用调试信息，并且不论表单是否验证成功都提交表单，便于对比后端的验证</li>

***

**timely** `{Number | Boolean}`  
默认：2  
是否启用实时验证，可用值:  

  * 0 || false: 关闭实时验证，将只在提交表单的时候进行验证</li>
  * 1 || true: 启用实时验证，在字段失去焦点后验证该字段</li>
  * 2: 启用实时验证，在输入的同时验证该字段</li>

***

**stopOnError** `{Boolean}`  
默认：false  
是否在验证出错时停止继续验证  

***

**showError** `{Number | Boolean | jqSelector}`  
默认：true  
控制是否显示错误消息，以及显示的位置，可用值：

  * 0 || false: 关闭错误消息</li>
  * 1 || true: 启用错误消息</li>
  * jqSelector: 启用错误消息，并且全部消息显示在jqSelector的位置</li>

***

**ignore** `{jqSelector}`  
指定需要忽略验证的元素的jQuery选择器，Example:   
```js
$('form').validator({
    ignore: ':hidden'
});
```

***

**rules** `{Object}`  
自定义用于当前实例的规则，Example:   
```js
$('form').validator({
    rules: {
        myRule: function(el, field, param){
            //do something...
        },
        another: [/^\w* $/, '请输入字母或下划线']
    },
    fields: {
        'foo': required;myRule[param];another'
    }
});
```

***

**messages** `{Object}`  
自定义用于当前实例的消息，Example:  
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

***

**fields** `{Object}`  
待验证的字段集合，键为字段的name值或者"#"+字段id。有两种用法：  

  1. 快捷字符串传参："name": "fieldLabel:rule1;rule2;rule3..."，其中fieldLabel可选，用于替换错误消息中的字段名字    2. 对象传参：
```js
fields: {
    "name": {
        rule: "fieldLabel:rule1;rule2;rule3...",
        msg: {
            rule1: "",
            rule2: "",
            rule3: "",
            ...
        },
        tip: "",
        ok: "",
        timely: false,
        target: ""
    }
}
```

  * fields[name].rule <em>{String}</em>
       字段的验证规则，多个规则用分号（;）分隔，支持使用方括号（[ ]）或者圆括号（( )）传参。<a href="#plugin_rule">查看内置规则</a> 
  * fields[name].msg <em>{Object}</em>
        自定义字段中每个规则的错误消息
  * fields[name].tip <em>{String}</em>
        自定义获得焦点时的友好提示信息
  * fields[name].ok <em>{String}</em>
        自定义字段验证成功后显示的消息
  * fields[name].timely <em>{Boolean}</em>
        是否启用实时验证，默认值继承自options的timely参数
  * fields[name].target <em>{jqSelector}</em>
        验证当前字段，但是实际上在target的元素上提示错误消息，  
        如果目标元素是消息的容器，即有className:"msg-box"，那么依据消息容器的配置来显示；  
        其他情况下都是以target元素为基准点，插入一条消息
        

        
***


**valid(form)** `{Function}`  
表单验证成功后的回调，有一个参数：当前表单对象，支持事件绑定


***


**invalid(form)** `{Function}`  
表单验证失败后的回调，有一个参数：当前表单对象，支持事件绑定

***
