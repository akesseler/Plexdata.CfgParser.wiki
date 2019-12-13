# ConfigExtension.FixupMarker Method 
 

This method is responsible to prepare value markers for output.

**Namespace:**&nbsp;<a href="9008c6c6-a15b-defa-c410-42b3bfdba834">Plexdata.CfgParser.Extensions</a><br />**Assembly:**&nbsp;Plexdata.CfgParser.NET (in Plexdata.CfgParser.NET.dll) Version: 1.0.1

## Syntax

**C#**<br />
``` C#
public static string FixupMarker(
	this char marker
)
```


#### Parameters
&nbsp;<dl><dt>marker</dt><dd>Type: System.Char<br />The value marker to be fixed up.</dd></dl>

#### Return Value
Type: String<br />The fixed up value marker.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type Char. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
As first it is checked whether provided marker is one of the supported value markers. If not, then the provided marker is replaced by current default value marker. Thereafter, the marker is extended by spaces. How many spaces are used and where the spaces are put depends on current configuration file style.

## See Also


#### Reference
<a href="5f9673e5-c869-cc09-c916-0224a5837cc7">ConfigExtension Class</a><br /><a href="9008c6c6-a15b-defa-c410-42b3bfdba834">Plexdata.CfgParser.Extensions Namespace</a><br />