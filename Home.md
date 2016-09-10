# In Progress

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

Delete the Class1.cs file from the project. Add the following folders to the project:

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



## Workflow Steps
1. [Write PowerShell Scripts](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/PowerShell-Scripts)
2. [Determine Class Models](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Class-Models)
3. [Write Script Retrieval Extension Method](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Script-Retrieval-Extension-Method)
4. [Write Script Executing Extension Method](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Script-Executing-Extension-Method)
5. [Create Web API Route](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Web-API-Route)
6. [Write Angular Service](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Angular-Service)
7. [Write Angular Directive Template](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Angular-Directive-Template)
8. [Write Angular Directive](https://github.com/JaimeStill/PowerShellAPIFramework/wiki/Angular-Directive)