# CapacityFormatter.GetFormat Method 
 

Returns an object that provides formatting services for the specified type.

**Namespace:**&nbsp;<a href="4b225805-39bf-1877-8745-4fad2cb6a25b">Plexdata.Formatters</a><br />**Assembly:**&nbsp;Plexdata.CapacityConverter (in Plexdata.CapacityConverter.dll) Version: 1.0.1

## Syntax

**C#**<br />
``` C#
public Object GetFormat(
	Type type
)
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />An object that specifies the type of format object to return.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />An instance of the object specified by format type, if the this implementation can supply that type of object; otherwise, `null`.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/849z1h5c" target="_blank">IFormatProvider.GetFormat(Type)</a><br />

## Remarks
This method represents the implementation of interface <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a>.

## See Also


#### Reference
<a href="9ad2a840-bea5-1535-52d0-744fde18965b">CapacityFormatter Class</a><br /><a href="4b225805-39bf-1877-8745-4fad2cb6a25b">Plexdata.Formatters Namespace</a><br />