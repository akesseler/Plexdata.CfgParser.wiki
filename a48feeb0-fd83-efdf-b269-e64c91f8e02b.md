# ConfigSection.Parse Method 
 

This method parses the provided *buffer* and tries to create an instance of class <a href="db4954b5-b77a-bff4-0357-7cb64688ccc3">ConfigSection</a> from it.

**Namespace:**&nbsp;<a href="f422fdc0-50e9-155d-277a-0fe1fbcbf70c">Plexdata.CfgParser.Entities</a><br />**Assembly:**&nbsp;Plexdata.CfgParser.NET (in Plexdata.CfgParser.NET.dll) Version: 1.0.1

## Syntax

**C#**<br />
``` C#
public static ConfigSection Parse(
	string buffer
)
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: System.String<br />The buffer to be parsed.</dd></dl>

#### Return Value
Type: <a href="db4954b5-b77a-bff4-0357-7cb64688ccc3">ConfigSection</a><br />An instance of class <a href="db4954b5-b77a-bff4-0357-7cb64688ccc3">ConfigSection</a> if parsing was successful.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentException</td><td>This exception is thrown if the buffer is null, or empty, or consists only of whitespaces.</td></tr><tr><td>FormatException</td><td>This exception is thrown in every case of a parsing issue. Such issues could for example be an invalid section title.</td></tr></table>

## Remarks
Parsing of the provided buffer is the way of how to create an instance of this class from a single line of a configuration file.

## See Also


#### Reference
<a href="db4954b5-b77a-bff4-0357-7cb64688ccc3">ConfigSection Class</a><br /><a href="f422fdc0-50e9-155d-277a-0fe1fbcbf70c">Plexdata.CfgParser.Entities Namespace</a><br /><a href="2aacaa3d-e1f9-9c8d-0112-5546a2e57568">ConfigSection.TryParse(String, ConfigSection)</a><br />