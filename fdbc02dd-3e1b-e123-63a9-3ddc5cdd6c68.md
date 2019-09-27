# CapacityConverter.Find Method (Decimal)
 

Finds a capacity entity by value.

**Namespace:**&nbsp;<a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters</a><br />**Assembly:**&nbsp;Plexdata.CapacityConverter (in Plexdata.CapacityConverter.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static CapacityEntity Find(
	decimal value
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">System.Decimal</a><br />The value to get a capacity entity for.</dd></dl>

#### Return Value
Type: <a href="0cc72e10-a321-398e-16ab-932f2862f9ba">CapacityEntity</a><br />One of the items in the list of used capacity entities or the default capacity entity.

## Remarks
This method finds the best fitting capacity entity by value. Best fitting means the capacity entity where the *value* divided by a capacity entity's value is greater than or equal to one.

## See Also


#### Reference
<a href="263b7f06-f8c8-5871-5311-dd1f5e2ad2c4">CapacityConverter Class</a><br /><a href="9eb351dd-bc77-9289-8133-a3bb9b6758f9">Find Overload</a><br /><a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters Namespace</a><br /><a href="fc479e91-e393-7ae6-eee7-14d86cfc1c3b">CapacityConverter.Default</a><br /><a href="4ea1856a-21c5-0118-3f61-f534b17d52d7">CapacityConverter.Capacities</a><br />