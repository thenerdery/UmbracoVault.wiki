Below is a list of supported built-in Umbraco property editors with the supported .Net types that we support and recommend mapping them to. Some specific .Net types are not fully supported due to limitations in type editor functionality or backing storage fields in Umbraco. These are called out where known, but may not be completely comprehensive.

When in doubt or running into issues, _anything_ will map to `System.String` so you can use that to assist in debugging.

## Basic Data Types 

| Property Editor | Recommended .Net Types | Notes |
| ---------------- | --------------------- | ----- |
| Checkbox List |  |
| Color Picker |  | 
| Content Picker | 
| Date/Time |  |
| Date |  |
| Dictionary Picker |  |
| Dropdown list multiple, publish keys |  |
| Dropdown list multiple |  |
| Dropdown List, publishing keys |  |
| Dropdown list |  |
| Folder Browser |  |
| Image Cropper |  |
| Integer |  |
| Macro Container |  |
| Media Picker |  |
| Member Picker |  |
| Multi-Node Tree Picker |  |
| Multiple Textstring |  |
| No edit |  |
| Picker Relations |  |
| Radiobutton list |  |
| Related Links  |  |
| Slider |  |
| Tags |  |
| Textbox Multiple |  |
| Textbox |  |
| True/false (Ja/Nej) | `System.Boolean` | Other fields can map but must contain the value `true` or `1` | 
| TinyMCE v3 wysiwyg | `System.String` | Eventually will add support for `System.Web.HtmlString` |
| Ultimate Picker |  |
| UltraSimpleEditor |  |
| Umbraco Usercontrol Wrapper |  |
| Upload field |  |
| XPath CheckBoxList |  |
| XPath DropDownList |  |

## Numeric types

* Byte
  * Numeric
  * Text Field
* Decimal
  * Text Field
* Double
  * Text Field
* Float
  * Text Field
* Int
  * Numeric
  * Text Field
* Long
  * Text Field
* SByte
  * Numeric
  * Text Field
* Short
  * Numeric
  * Text Field
* UInt
  * Text Field
* ULong
  * Text Field
* UShort
  * Numeric
  * Text Field

## Text types

* Char
  * Text Field
* String
  * Text Field
  * RichText
* HtmlString
  * Text Field
  * RichText
* RichText
  * RichText

## Array types

* Int32[] or int[]
  * Text Field of comma-delimited items
* String[]
  * Text Field of comma-delimited items
* IList<T>
  * Text Field of comma-delimited IDS which can be mapped to a model of type T

## DateTime

* DateTime
  * Date picker
  * Date picker with time
  * Text Field with content in a format supported by [DateTime.Parse](http://msdn.microsoft.com/en-us/library/system.datetime.parse%28v=vs.110%29.aspx)

## Objects

* Plain C# object with properties of supported types
  * Automatically mapped if used as properties of another type
  * Can be accessed directly using Vault.Context.GetContentById

## Enums

* enum
  * dropdown

## Notes

Note that these are documented for Umbraco _property editors_. Meaning, they do not necessarily have the same names as the default data type objects that exist in the Umbraco database and come as defaults in a vanilla Umbraco instance. For example, an Umbraco Data Type object of "Dropdown" has a property editor of "Dropdown list" but multiple "Dropdown list" data type objects can be created. We support all instances of data type objects using these given type _editors_. 

It is possible to create your own TypeHandlers to fill in any gaps or add additional support. Please see [Extending Vault]() for additional information on how to do this. Please also feel free to send a pull request or report an issue for any requests for adding additional support.

Lastly, the list is not necessarily comprehensive. Data Type editors may be paresable to other .Net types, but these are the types that are supported and tested by the team. Any issues with the translation from type editor value to object should be reported as an issue. 