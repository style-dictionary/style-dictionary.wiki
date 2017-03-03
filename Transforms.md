

```javascript
 StyleDictionary.registerTransform({
   name: 'color/rgb',
   type: 'value',
   matcher: function (prop) {
     return prop.attributes.category === 'color'
   },
   transformer: function (prop) {
     return Color(prop.original.value).rgbString();
   }
 });
```