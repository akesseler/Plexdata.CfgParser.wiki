# ValueConverter.ToDecimalNullable Method 
 

This internal method converts provided value into its nullable decimal representation.

**Namespace:**&nbsp;<a href="3df2fec6-0ab1-0878-ae5e-7e2b5b89f5d9">Plexdata.CfgParser.Converters</a><br />**Assembly:**&nbsp;Plexdata.CfgParser.NET (in Plexdata.CfgParser.NET.dll) Version: 1.0.2

## Syntax

**C#**<br />
``` C#
private static Object ToDecimalNullable(
	string value,
	CultureInfo culture
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The value to convert.</dd><dt>culture</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">System.Globalization.CultureInfo</a><br />The culture to be used to convert the value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />The object of the converted value.

## Remarks
This method parses provided value and tries to convert it from any number format. A `null` object is returned in case of provided value is `null` or empty or whitespace.

## See Also


#### Reference
<a href="5fbe0569-158d-3515-16c1-1575e72841d0">ValueConverter Class</a><br /><a href="3df2fec6-0ab1-0878-ae5e-7e2b5b89f5d9">Plexdata.CfgParser.Converters Namespace</a><br />