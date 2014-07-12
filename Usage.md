## niceValidator Usage
### 1. Include Resources
Before using this plug-in, ensure that you have included [jQuery](http://jquery.com/), requires 1.7 or later.  

* **Include directly**  
Just add a script, pass a parameter named "local", and the value is your local filename.
```html
<script src="path/to/validator/jquery.validator.js?local=en"></script>
```

* **Included by [RequireJS](http://requirejs.org/)**
```js
requirejs.config({
    paths: {
        validator: 'path/to/validator/local/en'
    }
});
```

* **Included by [Sea.js](http://seajs.org/docs/en.html)**
```js
seajs.config({
    paths: {
        validator: 'path/to/validator/local/en'
    }
});
```

### 2. Using It
There are two ways to initialize the form validation.