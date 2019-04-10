The ecodata-client-plugin uses various tag libraries to configure and start the form engine that enables the use of JSON form definitions.

There are Some attributes passed to the different tag libraries that change the behaviour of them. 

There are a few attributes that are very specific to certain view or model types, those attributes are documented in the relevant type. All other attributes are nominated global and are documented below.

# Global Attributes
* [printable](#printable)
* [edit](#edit)
* [model](#model)

## printable
## Data type
Hybrid, it can be a boolean or String. 
Valid String values are '' or 'pdf'
### Purpose
Signals that a form and all of contained view types will be displayed in a format suitable for printing.
If printable value is 'pdf' content will be displayed as in read-only mode with the exception that autocomplete types will be displayed as text with no help icon/

If printable value is true the form will be displayed in a format suitable for printing. Url will be displayed alongside the link text for example.

If printable is false it the form will be displayed either in view or edit mode according to edit attribute or noEdit parameter.

This attribute takes precedence over [edit](#edit).

## edit
## Data type
boolean 
### Purpose
Display a form in either edit mode if the value for this attribute is true using text fields for text typer for example, input controls ase enabled or read only if attribute is false, text values are displayed as labels, select boxes are not editable. 

This attribute has no effect if [printable](#printable) is not false.

## model
## Data type
String
### Purpose
This is the actual JSON definition for the form      