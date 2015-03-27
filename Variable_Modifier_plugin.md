# Variable Modifier plugin
Modifiers are little functions that are applied to a variable in the template before it is displayed or used in some other context. Modifiers can be chained together. 

The first parameter to the modifier plugin is the value on which the modifier is to operate. The rest of the parameters are optional, depending on what kind of operation is to be performed. 

The modifier has to return the result of its processing. 

* Register plugin
```javascript
jSmart.prototype.registerPlugin(
   'modifier', 
   'upper', 
   function(s)
   {
      return s.toUpperCase();
   }
);
```

* Use in the template
```smarty
   {$foo = 'bar'}
   {$foo} {$foo|upper}
```

* The result would be
```
   bar BAR
```