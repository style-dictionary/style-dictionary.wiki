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

## Built-in Transforms
[lib/common/transforms.js](https://github.com/amznlabs/style-dictionary/blob/master/lib/common/transforms.js)

<table>
  <thead>
   <tr>
     <th>Name</th>
     <th>Matcher</th>
     <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="3">Attribute Transforms</td>
    </tr>
    <tr>
      <td>attribute/cti</td>
      <td>all</td>
      <td>Adds: category, type, item, subitem, state. Based on path of the property.</td>
    </tr>
    <tr>
      <td>attribute/color</td>
      <td>attributes.category === 'color'</td>
      <td>Adds: hex, hsl, hsv, rgb, red, blue, green</td>
    </tr>
    <tr>
      <td colspan="3">Name Transforms</td>
    </tr>
    <tr>
      <td>name/human</td>
      <td>n/a</td>
      <td>padding base</td>
    </tr>
    <tr>
      <td>name/cti/camel</td>
      <td>n/a</td>
      <td>Ex. sizePaddingBase</td>
    </tr>
    <tr>
      <td>name/cti/kebab</td>
      <td>n/a</td>
      <td>Ex. size-padding-base</td>
    </tr>
    <tr>
      <td>name/cti/snake</td>
      <td>n/a</td>
      <td>Ex. size_padding_base </td>
    </tr>
    <tr>
      <td>name/cti/constant</td>
      <td>n/a</td>
      <td>Ex. SIZE_PADDING_BASE</td>
    </tr>
    <tr>
      <td>name/ti/constant</td>
      <td>n/a</td>
      <td>Ex. PADDING_BASE</td>
    </tr>
    <tr>
      <td>name/ti/pascal</td>
      <td>n/a</td>
      <td>Ex. SizePaddingBase </td>
    </tr>
    <tr>
      <td colspan="3">Value Transforms</td>
    </tr>
    <tr>
      <td>color/rgb</td>
      <td>attributes.category === 'color'</td>
      <td>rgb(255,255,255)</td>
    </tr>
    <tr>
      <td>color/rgb</td>
      <td>attributes.category === 'color'</td>
      <td>rgb(255,255,255)</td>
    </tr>
  </tbody>
</table>