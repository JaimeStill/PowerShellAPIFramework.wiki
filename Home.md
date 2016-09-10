## Setup

Check the version of PowerShell you have installed by opening up powershell and running:
```powershell
$PSVersionTable.PSVersion
```

![1 powershell version](https://cloud.githubusercontent.com/assets/14102723/18413431/d394a824-7775-11e6-9dad-be26af7a579f.png)

The version should be 5.0 or higher. If it is not, you can download the appropriate version of [Management Framework 5.0](https://www.microsoft.com/en-us/download/details.aspx?id=50395)

In Visual Studio, create a new Web Project as follows:

![2 web](https://cloud.githubusercontent.com/assets/14102723/18413447/42b8a822-7776-11e6-8037-8dd54dd87760.png)

Select the MVC template and ensure to check the box to add Web API references. Also, change Authentication to No Authentication. Click OK.

![3 web template](https://cloud.githubusercontent.com/assets/14102723/18413453/721bb9ec-7776-11e6-9f98-a4905d2d1f08.png)

Add a new Windows Class Library project to the PowerShellAPI solution by right-clicking the solution at the top of Solution Explorer -> Add -> New Project.

![4 class library](https://cloud.githubusercontent.com/assets/14102723/18413467/c532c9ae-7776-11e6-962e-5d0dc4b2cefc.png)

Delete the <code>Class1.cs</code> file from the project. Add the following folders to the project:

<pre>
Extensions
Models
Scripts
</pre>

The Project should look as follows when complete:

![5 add folders](https://cloud.githubusercontent.com/assets/14102723/18413478/fb9ed960-7776-11e6-9e38-3c83032856cb.png)

On the PowerShellAPI.Core project, right-click References -> Add Reference -> Browse in the left navbar -> Click Browse:

![6 add reference](https://cloud.githubusercontent.com/assets/14102723/18413493/5d6e2e66-7777-11e6-827d-5012938b778a.png)

Navigate to: <code>C:\Windows\Microsoft.NET\assembly\GAC_MSIL\System.Management.Automation\v4.0_3.0.0.0_{whatever is here}\System.Management.Automation.dll</code>

![7 system management automation](https://cloud.githubusercontent.com/assets/14102723/18413498/8d85ac46-7777-11e6-9239-9055a0d22e53.png)

Select the .dll, click Add, then click OK.

On the PowerShellAPI.Web project, right-click References -> Add Reference -> Projects in the left navbar -> Check PowerShellAPI.Core, then click OK.

![8 add core reference](https://cloud.githubusercontent.com/assets/14102723/18413504/b4a017ee-7777-11e6-9555-ff5f4e9d2285.png)

In the Package Manager Console, ensure the PowerShellAPI.Web project is set as Default project, then run the following:

<pre>
Install-Package AngularJS.Core
Install-Package toastr
</pre>

![9 install packages](https://cloud.githubusercontent.com/assets/14102723/18413509/d5cd22e0-7777-11e6-845a-cf6ef82ef12a.png)

In the <code>Scripts</code> folder, create a folder named <code>lib</code>. Delete the following files:

<pre>
angular-mocks.js
jquery-1.10.2.intellisense.js
jquery.validate* files
modernizr-*
</pre>

Move the rest of the files, with the exception of <code>_references.js</code>, to the lib folder.

Create a folder named <code>app</code> in the <code>Scripts</code> folder. In the <code>app</code> folder, create a folder named <code>core</code>. In the <code>core</code> folder, create a folder named <code>services</code>.

![10 scripts layout](https://cloud.githubusercontent.com/assets/14102723/18413527/61f9bbde-7778-11e6-8ccd-693d34b059ce.png)

In the <code>Scripts/app</code> folder, create an <code>app.js</code> file with the following content:

```js
var powershellApp = angular.module('app', []);
```

Open <code>App_Start/BundleConfig</code>, delete the existing bundles, and setup the bundles as follows:

```csharp
bundles.Add(new ScriptBundle("~/bundles/core").Include(
    "~/Scripts/lib/jquery-{version}.js",
    "~/Scripts/lib/bootstrap.js",    
    "~/Scripts/lib/respond.js",
    "~/Scripts/lib/toastr.js",
    "~/Scripts/lib/angular.js",
    "~/Scripts/app/*.js"));

bundles.Add(new ScriptBundle("~/bundles/app").Include(
    "~/Scripts/app/core/services/*.js",
    "~/Scripts/app/core/*.js"));

bundles.Add(new StyleBundle("~/content/css").Include(
    "~/Content/bootstrap.css",
    "~/Content/toastr.css",
    "~/Content/site.css"));
```

In the <code>Content</code> folder, create a folder named <code>templates</code>

Open <code>Controllers/HomeController.cs</code>, delete all of the action methods, then add the following action method, also adding a reference to <code>System.Threading.Tasks</code>:

```csharp
public Task<ActionResult> Index()
{
    return Task.Run(() =>
    {
        return (ActionResult)View();
    });
}
```

At this point, you will need to build the solution to generate the .dll reference to the .Core project. If this isn't done, Visual Studio will gripe when you try to add a Web API controller.

Right-Click Controllers -> Add -> Controller. Select Web API 2 Controller - Empty, then click Add.

![11 web api controller](https://cloud.githubusercontent.com/assets/14102723/18413539/d4afffc6-7778-11e6-84d7-6de927fcd766.png)

Name the controller <code>{whatever}ApiController</code>, then click Add. I named mine <code>WmiApiController</code>.

Expand the <code>Views/Home</code> folder, and delete <code>About.cshtml</code> and <code>Contact.cshtml</code>.

Open <code>Index.cshmtl</code> and replace the markup with the following:

```cshtml
@{
    ViewBag.Title = "Home Page";
}

<div class="jumbotron">
    <h1>PowerShell API</h1>
    <p class="lead">Angular / WebAPI interface for interacting with PowerShell</p>
    <p><a href="https://github.com/JaimeStill/PowerShellAPIFramework" target="_blank" class="btn btn-primary btn-lg">GitHub &raquo;</a></p>
</div>
<query-wmi></query-wmi>
```

Open <code>_Layout.cshtml</code> and replace the markup with the following:

```cshtml
<!DOCTYPE html>
<html ng-app="app">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>@ViewBag.Title - PowerShell API</title>
    @Styles.Render("~/content/css")
</head>
<body>
    <div class="container body-content">
        @RenderBody()
    </div>

    @Scripts.Render("~/bundles/core")
    @Scripts.Render("~/bundles/app")
    @RenderSection("scripts", required: false)
</body>
</html>
```

The following Angular services are added to <code>Scripts/app/core/services</code>. 

<code>toastrSvc</code> is used to manage toasts using toastr. I use it as a service like this so that I have standardized toastr options that only have to be set once. 

<code>utilitySvc</code> is used to provide client functionality that should be available across the application. In this case, it's only used to simplify the toasting of error messages.

### toastrSvc.js

```js
(function () {
    var toastrSvc = function () {
        var
            options = {
                "closeButton": false,
                "debug": false,
                "newestOnTop": false,
                "progressBar": true,
                "positionClass": "toast-top-right",
                "preventDuplicates": true,
                "onclick": null,
                "showDuration": "300",
                "hideDuration": "500",
                "timeOut": "3500",
                "extendedTimeOut": "300",
                "showEasing": "swing",
                "hideEasing": "linear",
                "showMethod": "slideDown",
                "hideMethod": "fadeOut"
            },
            alertSuccess = function (message, title) {
                toastr.success(message, title);
            },
            alertInfo = function (message, title) {
                toastr.info(message, title);
            },
            alertWarning = function (message, title) {
                toastr.warning(message, title);
            },
            alertError = function (message, title) {
                toastr.error(message, title);
            },
            setToastrOptions = function (options) {
                toastr.options = options;
            };

        toastr.options = options;

        return {
            alertSuccess: alertSuccess,
            alertInfo: alertInfo,
            alertWarning: alertWarning,
            alertError: alertError,
            setToastrOptions: setToastrOptions
        };
    };

    powershellApp.factory('toastrSvc', toastrSvc);
}());
```

### utilitySvc.js

```js
(function () {
    var utilitySvc = function (toastrSvc) {
        toastErrorMessage = function (err, message) {
            if (err.ExceptionMessage) {
                toastrSvc.alertError(err.ExceptionMessage, message);
            } else if (err.Message) {
                toastrSvc.alertError(err.Message, message);
            } else if (err) {
                toastrSvc.alertError(err, message);
            } else {
                toastrSvc.alertError("Unspecified Error Interacting with PowerShell API", message);
            }
        };

        return {
            toastErrorMessage: toastErrorMessage
        };
    };

    utilitySvc.$inject = ['toastrSvc'];
    powershellApp.factory('utilitySvc', utilitySvc);
}());
```

## Workflow Steps
1. [Write PowerShell Scripts](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/PowerShell-Scripts)
2. [Determine Class Models](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Class-Models)
3. [Write Script Retrieval Extension Method](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Script-Retrieval-Extension-Method)
4. [Write Script Executing Extension Method](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Script-Executing-Extension-Method)
5. [Create Web API Route](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Web-API-Route)
6. [Write Angular Service](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Angular-Service)
7. [Write Angular Directive Template](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Angular-Directive-Template)
8. [Write Angular Directive](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Angular-Directive)