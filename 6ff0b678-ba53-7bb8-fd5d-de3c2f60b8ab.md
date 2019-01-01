# BinConverterSettings.AddressDelimiterValue Property 
 

Gets or sets the character to be used as delimiter between the address block and the rest of the output. The default value is a colon.

**Namespace:**&nbsp;<a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters</a><br />**Assembly:**&nbsp;Plexdata.BinConverter (in Plexdata.BinConverter.dll) Version: 1.0.0.0

## Syntax

**C#**<br />
``` C#
public char AddressDelimiterValue { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a><br />Set the value of property <a href="aa67c865-18ad-a55f-5a90-35973f3ca0b7">AddressDelimiterWidth</a> to zero to disable the usage of the address delimiter.

#### Implements
<a href="fb8f1913-df1f-f817-394c-7cbd5118f81f">IBinConverterSettings.AddressDelimiterValue</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>This exception is thrown in case of provided value is one of the control characters.</td></tr></table>

## Remarks
The address delimiter is ignored if the address section is invisible.

## See Also


#### Reference
<a href="f28cc90b-d307-97a0-e433-7333a7887bf2">BinConverterSettings Class</a><br /><a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters Namespace</a><br /><a href="aa67c865-18ad-a55f-5a90-35973f3ca0b7">IBinConverterSettings.AddressDelimiterWidth</a><br />