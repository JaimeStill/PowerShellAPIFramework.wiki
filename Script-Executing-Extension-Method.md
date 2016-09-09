# In Progress

## [PowerShellAPIFramework.Core/Extensions/WmiExtensions.cs](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Core/Extensions/WmiExtensions.cs)

For detailed information on using the [<code>System.Management.Automation</code>](https://msdn.microsoft.com/en-us/library/system.management.automation(v=vs.85).aspx) library, see [Writing a Windows PowerShell Host Application](https://msdn.microsoft.com/en-us/library/ee706563(v=vs.85).aspx).

The Extension Method will be executable on an instance of [<code>QueryWmiModel</code>](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Core/Models/QueryWmiModel.cs) and return an [<code>IEnumerable\<ResultModel\></code>](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Core/Models/ResultModel.cs).

```csharp
public static async Task<IEnumerable<ResultModel>> QueryWmi(this QueryWmiModel model)
```

An [<code>InitialSessionState</code>](https://msdn.microsoft.com/en-us/library/system.management.automation.runspaces.initialsessionstate%28v=vs.85%29.aspx?f=255&MSPPError=-2147217396) is created with the default available cmdlets, and the <code>ExecutionPolicy</code> is set to <code>Unrestricted</code>.

```csharp
List<ResultModel> results = new List<ResultModel>();
InitialSessionState iss = InitialSessionState.CreateDefault();
iss.ExecutionPolicy = Microsoft.PowerShell.ExecutionPolicy.Unrestricted;
```

A [<code>Runspace</code>](https://msdn.microsoft.com/en-us/library/system.management.automation.runspaces.runspace(v=vs.85).aspx) context is created, the <code>InitialSessionState</code> is passed into the constructor of the <code>Runspace</code> object, and the runspace is opened.

```csharp
using (Runspace rs = RunspaceFactory.CreateRunspace(iss))
{
    rs.Open();
    ...
}
```

The script for the class is retrieved using the [<code>GetTextFromEmbeddedResource()</code>](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Core/Extensions/UtilityExtensions.cs) extension method, then passed into a new instance of the [<code>Command</code>](https://msdn.microsoft.com/en-us/library/system.management.automation.runspaces.command(v=vs.85).aspx) class (true is specified as the second argument to indicate that the command is a script). All of the parameters from the model are added to Command's [<code>Parameters</code>](https://msdn.microsoft.com/en-us/library/system.management.automation.runspaces.command.parameters%28v=vs.85%29.aspx?f=255&MSPPError=-2147217396) collection. Notice that, although the parameters are defined in the script with a <code>$</code> prefix, they are referenced without.

```csharp
var script = string.Empty;
script = await ("PowerShellAPIFramework.Core.Scripts.query-wmi.ps1").GetTextFromEmbeddedResource();

Command queryWmi = new Command(script, true);
queryWmi.Parameters.Add("query", model.query);
queryWmi.Parameters.Add("properties", model.properties);
queryWmi.Parameters.Add("computername", model.computername);
queryWmi.Parameters.Add("wmiNamespace", model.wmiNamespace);
queryWmi.Parameters.Add("credential", new PSCredential(model.username, model.securePassword));
```

A [<code>PowerShell</code>](https://msdn.microsoft.com/en-us/library/system.management.automation.powershell(v=vs.85).aspx) context is created, the runspace is assigned, the command is added to the pipeline, and the results are retrieved by invoking the pipeline.

```csharp
using (PowerShell ps = PowerShell.Create())
{
    ps.Runspace = rs;
    ps.Commands.AddCommand(queryWmi);
    var psResults = ps.Invoke();
}
```

If the pipeline had errors and the number of error objects in the stream is greater than zero, the exception messages are aggregated using the [<code>GetExceptionMessageChain()</code>](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Core/Extensions/UtilityExtensions.cs) extensions method and re-thrown.

```csharp
if (ps.HadErrors)
{
    if (ps.Streams.Errors.Count > 0)
    {
        var exceptions = new StringBuilder();

        foreach (var error in ps.Streams.Error)
        {
            exceptions.AppendLine(error.Exception.GetExceptionMessageChain());
        }

        throw new Exception(excpetions.ToString());
    }
}
```

Otherwise, the [<code>Collection\<PSObject\></code>](https://msdn.microsoft.com/en-us/library/system.management.automation.psobject(v=vs.85).aspx) is enumerated, the <code>Properties</code> collection is cast to an [<code>IEnumerable\<PropertyValueModel\></code>](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Core/Models/PropertyValueModel.cs), and assigned to a [<code>ResultModel</code>](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Core/Models/ResultModel.cs) object. After the enumeration completes, the results are returned.

```csharp
foreach (var result in psResults)
{
    var resultModel = new ResultModel
    {
        propertyValues = result.Properties.Select(x => new PropertyValueModel
        {
            property = x.Name,
            value = x.Value
        }).AsEnumerable()
    };

    results.Add(resultModel);
}
...
return results.AsEnumerable();
```

If, at any time an exception is caught, the messages are aggregated and re-thrown.

```csharp
catch (Exception ex)
{
    throw new Exception(ex.GetExceptionMessageChain());
}
```