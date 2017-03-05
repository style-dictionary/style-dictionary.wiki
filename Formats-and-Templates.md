## Adding Custom Formats and Templates

```javascript
const StyleDictionary = require('style-dictionary');
const styleDictionary = StyleDictionary.extend('config.json');
 
styleDictionary.registerFormat({
  name: 'json',
  formatter: function(dictionary) {
    return JSON.stringify(dictionary.properties, null, 2);
  }
});

styleDictionary.buildAllPlatforms();
```

## Built in Formats

