## [PowerShellAPIFramework.Core/Models](https://github.com/JaimeStill/PowerShellAPIFramework/tree/master/PowerShellAPIFramework.Core/Models)

The Class Models to be created serve two purposes: to represent the data to be sent / received from PowerShell, and to represent the data to be sent / received from Angular as JSON objects. With this in mind, a few things need to be covered.

Let's review the parameters contained in the PowerShell script written in the first step:

<pre>
string       $query
string[]     $properties
string       $computername
string       $wmiNamespace
PSCredential $credential
</pre>

Because these properties will be bound to an Angular directive, there isn't a JSON object that corresponds to [<code>PSCredential</code>](https://msdn.microsoft.com/en-us/library/system.management.automation.pscredential(v=vs.85).aspx). What data is needed to construct a [<code>PSCredential</code>](https://msdn.microsoft.com/en-us/library/ms567279(v=vs.85).aspx) object?

```csharp
public PSCredential(string username, SecureString password)
```

With this in mind, a class model that represents the script parameters can be written as follows:

```csharp
public class QueryWmiModel
{
    public string query { get; set; }
    public string[] properties { get; set; }
    public string computername { get; set; }
    public string wmiNamespace { get; set; }
    public string username { get; set; }
    public string password { get; set; }
    public SecureString securePassword
    {
        get
        {
            var value = new SecureString();

            foreach (var c in password)
            {
                value.AppendChar(c);
            }

            return value;
        }
    }
}
```

As said above, we will not only be sending data to PowerShell, but also receiving data. Data returned from PowerShell will be returned as a [<code>Collection\<PSObject\></code>](https://msdn.microsoft.com/en-us/library/system.management.automation.psobject(v=vs.85).aspx). [<code>PSObject</code>](https://msdn.microsoft.com/en-us/library/system.management.automation.psobject%28v=vs.85%29.aspx?f=255&MSPPError=-2147217396) contains a collection called [<code>Properties</code>](https://msdn.microsoft.com/en-us/library/system.management.automation.psobject.properties(v=vs.85).aspx) that contains the data we need. Each property is a [<code>PSPropertyInfo</code>](https://msdn.microsoft.com/en-us/library/system.management.automation.pspropertyinfo(v=vs.85).aspx) instance that contain a <code>string Name</code> property, which represents the property name, and an <code>object Value</code> property, which represents the data for that instance.

With this in mind, the remaining two class model is as follows:

```csharp
public class PropertyValueModel
{
    public string name { get; set; }
    public object value { get; set; }
}

public class ResultModel
{
    public IEnumerable<PropertyValueModel> propertyValues { get; set; }
}
```

Each <code>PSObject</code> returned will be represented by a <code>ResultModel</code> object. Given the retrieved properties will not be known until runtime, each property and its corresponding value are represented by an instance of <code>PropertyValueModel</code>, which are contained in the <code>propertyValues</code> collection in <code>ResultModel</code>.