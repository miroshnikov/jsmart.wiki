# Function plugin
All attributes passed to template functions from the template are contained in the `params` object.

`data` is an object passed to [fetch()](fetch).

* Register plugin
```javascript
   jSmart.prototype.registerPlugin(
      'function', 
      'sayHello', 
      function(params, data)
         {
            var s = 'Hello ';
            if ('to' in params)
            {
               s += params['to'];
            }
            return s;
          }
      );
```

* Use in the template
```smarty
   {sayHello to='Everybody'}
```

* The result would be
```
   Hello Everybody
```
