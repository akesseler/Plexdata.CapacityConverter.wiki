# CapacityEntity.Format Method (Decimal, Int32, Boolean)
 

Formats provided value according to current settings.

**Namespace:**&nbsp;<a href="fa58c154-2a60-f9bf-dc2b-12a601b6a5e1">Plexdata.Converters.Entities</a><br />**Assembly:**&nbsp;Plexdata.CapacityConverter (in Plexdata.CapacityConverter.dll) Version: 1.0.1

## Syntax

**C#**<br />
``` C#
public string Format(
	decimal value,
	int decimals,
	bool calculate
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">System.Decimal</a><br />The value to be formatted.</dd><dt>decimals</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of decimal digits to be used for calculation.</dd><dt>calculate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True to force a result calculation, otherwise false.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string representation of formatted value.

## Remarks
This method formats provided value according to current settings.

## See Also


#### Reference
<a href="0cc72e10-a321-398e-16ab-932f2862f9ba">CapacityEntity Class</a><br /><a href="92315638-6300-e37c-1c58-6774e09c3dbb">Format Overload</a><br /><a href="fa58c154-2a60-f9bf-dc2b-12a601b6a5e1">Plexdata.Converters.Entities Namespace</a><br /><a href="20ad3114-8b61-1e85-6324-a43342b54138">CapacityEntity.Format(Decimal, String, Int32, Boolean, Boolean, NumberFormatInfo)</a><br />