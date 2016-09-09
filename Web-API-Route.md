## [PowerShellAPIFramework.Web/Controllers/WmiApiController.cs](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Web/Controllers/WmiApiController.cs)

For detailed information on Web API, see [Building Web APIs with ASP.NET](http://www.asp.net/aspnet/overview/building-web-apis-with-aspnet).

Here, we are defining an HTTP Request that an Angular Service can call and pass data to / retrieve data from in order to execute the desired PowerShell script. 

I prefer to use [<code>Route Attributes</code>](http://www.asp.net/web-api/overview/web-api-routing-and-actions/attribute-routing-in-web-api-2) to define the URL that the HTTP Request can be reached. The [<code>HttpMethod</code>](https://msdn.microsoft.com/en-us/library/system.web.httprequest.httpmethod(v=vs.110).aspx) is also specified, indicating the type of HTTP Request that the route corresponds to. Since I am sending a JSON object in the body of the request, this will be an <code>HttpPost</code> method.

The signature of the actual method should emulate the details of the extension method that was created to execute the PowerShell script. It returns an <code>IEnumerable\<ResultModel\></code> and receives an instance of <code>QueryWmiModel</code>. Given all of the above information, the Web API method that is used to execute the <code>query-wmi.ps1</code> script is as follows:

```csharp
[Route("api/wmi/queryWmi")]
[HttpPost]
public async Task<IEnumerable<ResultModel>> QueryWmi(QueryWmiModel model)
{
    return await model.QueryWmi();
}
```