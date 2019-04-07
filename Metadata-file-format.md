The ecodata-client-plugin renders forms based on instructions contained in a JSON file.
See [examples](https://github.com/AtlasOfLivingAustralia/ecodata-client-plugin/tree/master/grails-app/conf/example_models) for some examples.

All models must have the structure as illustrated below:
```
{
   "name":"model name",
   "title":"optional title",
   "dataModel":[],
   "viewModel":[]
}
```
* The title will be used to render a form title if present.
* The dataModel element must be an array of objects, each describing a single data item that will be captured by the form.
* The viewModel element must be an array of objects, each describing how some data will be presented on the generated form. 

# Data types

Each object in the dataModel element above should have the following structure:
```
{
    "dataType": <data type>
    "name": <string>
    "constraints": <array or computed expression>
    "computed": <computed expression object>
    "validate": <list of validation strings>
}
```

## Supported data types
* text 
* stringList
* number
* date
* time
* set
* list
* species
* image
* boolean
* document
* feature
* geoMap
* photoPoints

# View types
Each object in the viewModel element above should have the following structure:
An element can be a display element or a view of an item in the dataModel.
```
{
    "type":<view type. On of the supported view types described below>
    "source":<reference to the name field in a dataType definition or a literal string>
    "items":<array of nested view items or literals>
    "title":<Label displayed for the element>
    "boxed":<boolean. If true will display this element within a box> 
}
```

## Supported view types
* [literal](#literal)
* [row](#row)
* col
* section
* repeat (list)
* table (list)
* text (text)
* textarea (text)
* readOnlyText (text) 
* selectOne (text)
* selectManyCombo (text)
* select2 (text)
* link (text)
* selectMany (stringList)
* select2Many (stringList)
* selectManyCombo (stringList)
* number (number)
* currency (number)
* wordCloud (set)
* image (image)
* imageDialog (image)
* embeddedImage (image)
* document (document)
* autocomplete (species)
* speciesSelect (species)
* speciesSearchWithImagePreview (species)
* date (date)
* time (date)
* geoMap (geoMap)
* feature (feature)

### literal
#### Purpose
Display text in source element, including html verbatim
#### Supported model types
None. This view type does not use any backing data type.
#### Example
```
{
              "source": "<a href='https://www.ala.org.au/faq/species-identification/' target='_blank'>Species identification FAQ</a>",
              "type": "literal"
            }
```

### row
#### Purpose
Contained `items` for this type will be displayed in a separate row.
#### Supported model types
None. This view type does not use any backing data type.
#### Example
```
        {
          "computed": null,
          "type": "row",
          "items": [
            {
              "source": "<a href='https://www.ala.org.au/faq/species-identification/' target='_blank'>Species identification FAQ</a>",
              "type": "literal"
            }
          ]
        }
```

