## [PowerShellAPIFramework.Web/Scripts/app/core/services/wmiSvc.js](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Web/Scripts/app/core/services/wmiSvc.js)

For more details on AngularJS Services, see [AngularJS Developer Guide - Services](https://docs.angularjs.org/guide/services).

The service provides two main features: models that can be accessed by directives for data-binding, and methods for executing [<code>$http</code>](https://docs.angularjs.org/api/ng/service/$http) calls to the Web API. This service will provide data models for both the data sent to the Web API method, and the data returned by the Web API method. It will also provide a function for calling the Web API method from the client.

Before defining the models and functions, the service definition needs to be defined. In this service, the AngularJS [<code>$http</code>](https://docs.angularjs.org/api/ng/service/$http) and [<code>$q</code>](https://docs.angularjs.org/api/ng/service/$q) modules are injected into the service function, as well as the [<code>utilitySvc</code>](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Web/Scripts/app/core/services/utilitySvc.js) and [<code>toastrSvc</code>](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Web/Scripts/app/core/services/toastrSvc.js). These injected service names are aliased using an explicit [<code>$inject</code>](https://docs.angularjs.org/api/auto/service/$injector) on the service function. Finally, the service is injected as a factory service to the publicly available [Module](https://docs.angularjs.org/guide/module) that makes up the AngularJS app.

```js
(function () {
    var wmiSvc = function ($http, $q, utilitySvc, toastrSvc) {
        // service code goes here
    };

    wmiSvc.$inject = ['$http', '$q', 'utilitySvc', 'toastrSvc'];
    powershellApp.factory(
}());
```

First, the model that represents the user input and represents the parameters that are passed to the PowerShell script is defined. Note that models are defined as JSON, but are serialized to the appropriate CLR type specified as the argument for the method automatically by the [Web API Model Binder](http://www.asp.net/web-api/overview/formats-and-model-binding). Note also that default values can be initialized in the model definition.

```js
queryModel = {
    query: '',
    properties: [],
    computername: '',
    wmiNamespace: 'root\\cimv2',
    username: '',
    password: ''
}
```

The model that represents the results returned by the Web API method is merely an object containing an array:

```js
resultsModel = {
    results: []
}
```

The service then defines a function for interacting with the Web API method using the promise pattern, which is accomplished using the AngularJS <code>$q</code> module. The promise pattern provides a mechanism for invoking long running tasks on the main thread of execution from the client without blocking that thread. If the promise is resolved, it will return to the function that called it as a <code>then</code> callback function. If it is rejected, it will return to the function that called it as an <code>catch</code> callback function. There is also a <code>finally</code> callback function that can be called regardless of whether the call was successful or unsuccessful. I tend to use <code>finally</code> to clear the loading state when disabling buttons and things of that nature.

The <code>$http</code> function that is called operates similar to the promise pattern. An HTTP request is sent off to the specified API route using the specified HTTP method, and optionally providing the request body with the data that should be received by Web API. If the Web API method returns successfully, the <code>success</code> callback function is executed. If an exception is thrown during the method call, the error callback function is called, and the exception object that is returned can be accessed as an argument to the anonymous callback function.

With this information, here is the service function for calling the Web API method:

```js
queryWmi = function (model) {
    var deferred = $q.defer();

    $http({
        url: '/api/wmi/queryWmi',
        method: 'POST',
        data: model
    }).success(function (data) {
        resultsModel.results = data;
        if (resultsModel.results.length < 1) {
            toastrSvc.alertWarning("The provided query completed successfully, but did not return any results");
        }
        deferred.resolve();
    }).error(function (err) {
        console.log(err);
        utilitySvc.toastErrorMessage(err, "Error Querying WMI");
        deferred.reject(err);
    });

    return deferred.promise;
}
```

Finally, the models and functions of the service need to be returned so that they can be accessed by the features that consume them:

```js
return {
    queryModel: queryModel,
    resultsModel: resultsModel,
    queryWmi: queryWmi
};
```