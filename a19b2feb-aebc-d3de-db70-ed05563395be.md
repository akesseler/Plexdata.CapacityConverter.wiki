# CapacityFormatter.Format Method 
 

Converts the value of a specified object to an equivalent string representation using specified format and culture-specific formatting information.

**Namespace:**&nbsp;<a href="4b225805-39bf-1877-8745-4fad2cb6a25b">Plexdata.Formatters</a><br />**Assembly:**&nbsp;Plexdata.CapacityConverter (in Plexdata.CapacityConverter.dll) Version: 1.0.1

## Syntax

**C#**<br />
``` C#
public string Format(
	string format,
	Object value,
	IFormatProvider provider
)
```


#### Parameters
&nbsp;<dl><dt>format</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A format string containing formatting specifications.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />An object to format.</dd><dt>provider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">System.IFormatProvider</a><br />An object that supplies format information about the current instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string representation of the *value*, formatted as specified by *format* and *provider*.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/cw02217w" target="_blank">ICustomFormatter.Format(String, Object, IFormatProvider)</a><br />

## Remarks
This method converts the value of a specified object to an equivalent string representation using specified format and culture-specific formatting information. An empty string is returned in case of the *value* is `null`. In contrast to that, the standard object formatting behaviour takes place in case of the *provider* is not an instance of this class.

## See Also


#### Reference
<a href="9ad2a840-bea5-1535-52d0-744fde18965b">CapacityFormatter Class</a><br /><a href="4b225805-39bf-1877-8745-4fad2cb6a25b">Plexdata.Formatters Namespace</a><br />