# BinConverter.Convert Method (Byte[])
 

This method converts provided *buffer* into its representation of the hexadecimal output.

**Namespace:**&nbsp;<a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters</a><br />**Assembly:**&nbsp;Plexdata.BinConverter (in Plexdata.BinConverter.dll) Version: 1.0.0.0

## Syntax

**C#**<br />
``` C#
public string Convert(
	byte[] buffer
)
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The buffer to be converted into a hexadecimal output.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string representing the hexadecimal output of provided buffer.

#### Implements
<a href="0684a6d5-7561-ce0b-58e6-c8cf0b5ee10c">IBinConverter.Convert(Byte[])</a><br />

## Remarks
The whole buffer is taken for conversion.

## See Also


#### Reference
<a href="a4296831-577c-29bf-3f2b-bc0d450a2431">BinConverter Class</a><br /><a href="776cc37a-3f66-aec1-6995-00833232e65c">Convert Overload</a><br /><a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters Namespace</a><br /><a href="b23b0477-6510-f926-cbb1-18e0d1d42de3">IBinConverter.Convert(Byte[], Int32)</a><br />