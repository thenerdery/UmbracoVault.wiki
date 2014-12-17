Below is a list of supported .NET types, with the supported Umbraco types underneath. Each listed .NET type will be automatically mapped to a model if the associated Umbraco property type is one of the types listed below it. Umbraco types are only supported if they are able to correctly contain all possible values of the .NET type. This is why several of the numeric types do not list numeric as a supported type.

It is possible to create your own TypeHandlers to fill in any gaps. Please see <Extending Vault> for additional information on how to do this.

## Basic Types

<http://msdn.microsoft.com/en-us/library/ya5y69ds(v=vs.90).aspx>

Note that the corresponding Umbraco data types are for the type _editors_, not necessarily the same names as the default data type objects that come pre-installed with a vanilla Umbraco instance.

| | Checkbox List | Color Picker | Content Picker | Date/Time | Date | Dictionary Picker | Dropdown list multiple, publish keys | Dropdown list multiple | Dropdown List, publishing keys | Dropdown list | Folder Browser | Image Cropper | Integer | Macro Container | Media Picker | Member Picker | Multi-Node Tree Picker | Multiple Textstring | No edit | Picker Relations | Radiobutton list | Related Links | Slider | Tags | Textbox Multiple | Textbox | TinyMCE v3 wysiwyg | Ultimate Picker | UltraSimpleEditor | Umbraco Usercontrol Wrapper | Upload field | XPath CheckBoxList | XPath DropDownList |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `System.Boolean` (`bool`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.Byte` (`byte`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.SByte` (`sbyte`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.Char` (`sbyte`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.Decimal` (`decimal`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.Double` (`double`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.Single` (`float`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.Int16` (`short`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.UInt16` (`ushort`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.Int32` (`int`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.UInt32` (`uint`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.Int64` (`long`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.UInt64` (`ulong`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.String` (`string`) | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.Object` | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| `System.DateTime` | | | | :black_small_square: | :black_small_square: | | | | | | | | | | | | | | | | | | | | | | | | | | | | |

## Numeric types

* Bool
  * Checkbox
  * Text Field (case-insensitive "true" and "1" map as true, any others map as false)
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


