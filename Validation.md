### Basic validation
Form elements rendered by the ecodata-client-plugin depend on the jQueryValidationEngine library for validation functionality.  https://github.com/posabsolute/jQuery-Validation-Engine

Validation constraints for a data model item are specified by the "validate" attribute.

```javascript
{ 
    "name":"item1",
    "dataType":"number",
    "validate":"min[0],max[100]"
}
```

The accepted values for this attribute are defined by the jQueryValidationEngine library.
The renderer will automatically specify "custom[number],min[0]" for data items with a "number" "dataType".  "
min[0]" will only be included if it is not specified in the "validate" attribute.
'number', 'integer', 'url', 'date', 'phone' can all be included without the enclosing custom[], which will be added by the framework.


### Conditional validation


### Computed validation


### Warnings
