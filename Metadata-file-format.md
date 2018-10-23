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

