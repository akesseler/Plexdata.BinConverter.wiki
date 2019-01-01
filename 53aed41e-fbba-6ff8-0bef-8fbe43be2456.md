# BinConverter.GetAddrFormatExpectedSize Method 
 

This method determines the number of characters needed to format an address.

**Namespace:**&nbsp;<a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters</a><br />**Assembly:**&nbsp;Plexdata.BinConverter (in Plexdata.BinConverter.dll) Version: 1.0.0.0

## Syntax

**C#**<br />
``` C#
private int GetAddrFormatExpectedSize()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of characters to format an address.

## Remarks
The returned value is nothing else but the current address size that is just multiplied by two.

## See Also


#### Reference
<a href="a4296831-577c-29bf-3f2b-bc0d450a2431">BinConverter Class</a><br /><a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters Namespace</a><br /><a href="18366832-ce5d-963b-c93b-293c1f470d05">IBinConverterSettings.AddressSize</a><br />