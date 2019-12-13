# ValueConverter.ToDateTimeStandard Method 
 

This internal method converts provided value into its date and time representation.

**Namespace:**&nbsp;<a href="3df2fec6-0ab1-0878-ae5e-7e2b5b89f5d9">Plexdata.CfgParser.Converters</a><br />**Assembly:**&nbsp;Plexdata.CfgParser.NET (in Plexdata.CfgParser.NET.dll) Version: 1.0.1

## Syntax

**C#**<br />
``` C#
private static Object ToDateTimeStandard(
	string value,
	CultureInfo culture
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The value to convert.</dd><dt>culture</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">System.Globalization.CultureInfo</a><br />The culture to be used to convert the value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />The object of the converted value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>This exception is thrown if provided value is null or empty or whitespace.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a></td><td>Other exceptions form underlying type converter are also possible!</td></tr></table>

## Remarks
This method parses provided value and tries to convert it by using the culture's date time format.

## See Also


#### Reference
<a href="5fbe0569-158d-3515-16c1-1575e72841d0">ValueConverter Class</a><br /><a href="3df2fec6-0ab1-0878-ae5e-7e2b5b89f5d9">Plexdata.CfgParser.Converters Namespace</a><br />