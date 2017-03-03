Transforms are functions that transform a property so that each platform can consume the property in different ways. A simple example is changing pixel values to point values for iOS and dp or sp for Android. Transforms are applied sequentially and in a non-desctructive way so each platform can transform the properties.

## Types
There are 3 types of transforms: attribute, name, and value.
**attribute:** 

A transform consists of 4 parts: type, name, matcher, and transformer. Transforms are run on all properties where the matcher returns true. NOTE: if you don't provide a matcher function, it will match all properties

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