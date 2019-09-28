# CapacityConverter.Convert Method (Decimal, String, Int32, CultureInfo)
 

Converts provided value into its string representation.

**Namespace:**&nbsp;<a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters</a><br />**Assembly:**&nbsp;Plexdata.CapacityConverter (in Plexdata.CapacityConverter.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static string Convert(
	decimal value,
	string unit,
	int decimals,
	CultureInfo culture
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">System.Decimal</a><br />The value to be converted.</dd><dt>unit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The unit to get a capacity entity for.</dd><dt>decimals</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of decimal digits used for calculation.</dd><dt>culture</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">System.Globalization.CultureInfo</a><br />The culture to be used for conversion.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string representation of converted value.

## Remarks
This method converts provided value into its string representation by finding the best fitting capacity entity and using it to format provided value afterwards.

## See Also


#### Reference
<a href="263b7f06-f8c8-5871-5311-dd1f5e2ad2c4">CapacityConverter Class</a><br /><a href="fd52a53d-e053-dbe5-7b6a-7112e784d9a6">Convert Overload</a><br /><a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters Namespace</a><br /><a href="1dc51040-85ca-0423-4a97-65e4b349ad3c">CapacityConverter.Convert(Decimal)</a><br /><a href="3122d09f-b9df-51a9-ee56-3c7cde30dc15">CapacityConverter.Convert(Decimal, String)</a><br /><a href="adc9bdd9-3a74-b56b-a299-2483f43b15d5">CapacityConverter.Convert(Decimal, String, Int32)</a><br />