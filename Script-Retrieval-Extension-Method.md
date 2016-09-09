## [PowerShellAPIFramework.Core/Extensions/UtilityExtensions.cs](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Core/Extensions/UtilityExtensions.cs)

Before the script can be executed, it must be retrieved from the assembly. Using [<code>System.Reflection.Assembly</code>](https://msdn.microsoft.com/en-us/library/system.reflection.assembly(v=vs.110).aspx), the resource stream for [the embedded resource can be retrieved](https://msdn.microsoft.com/en-us/library/xc4235zt(v=vs.110).aspx) by [getting the exectuting assembly](https://msdn.microsoft.com/en-us/library/system.reflection.assembly.getexecutingassembly(v=vs.110).aspx). Using a <code>StreamReader</code>, the text from the file can be assigned to a variable and returned.

To do this, an extension method is created for <code>string</code> that represents the fully-qualified name of the resource to be retrieved.

```csharp
// Thanks to PetSerAl and Jaime Macias on StackOverflow
// http://stackoverflow.com/questions/39359587/load-c-sharp-embedded-resource-path-into-powershell-command-class
public static async Task<string> GetTextFromEmbeddedResource(this string resourceName)
{
    string text = string.Empty;

    using (var stream = Assembly.GetExecutingAssembly().GetManifestResourceStream(resourceName))
    {
        using (StreamReader reader = new StreamReader(stream))
        {
            text = await reader.ReadToEndAsync();
        }
    }

    return text;
}
```