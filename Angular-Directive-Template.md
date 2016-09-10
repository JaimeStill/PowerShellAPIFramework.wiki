## [PowerShellAPIFramework.Web/Content/templates/query-wmi.html](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Web/Content/templates/query-wmi.html)

For more information on directives, see [AngularJS Developer Guide - Directives](https://docs.angularjs.org/guide/directive#!).

Before writing the JavaScript code for a directive, I prefer to build out the HTML template so that I can capture the data and interactions that will be needed by the directive apart from what will be consumed by the injected service.

The bindings for <code>username</code>, <code>password</code>, <code>computername</code>, <code>wmiNamespace</code>, and <code>query</code> are pretty straightforward. They make use of the [<code>ngModel</code>](https://docs.angularjs.org/api/ng/directive/ngModel) directive to provide two-way bindings to the model that contains these properties. Here are all of their model bindings:

```html
<input ng-model="model.username" class="form-control" />
...
<input ng-model="model.password" class="form-control" type="password" />
...
<input ng-model="model.computername" class="form-control" />
...
<input ng-model="model.wmiNamespace" class="form-control" />
...
<textarea rows="18" ng-model="model.query" class="form-control code-area" spellcheck="false"></textarea>
```

The bindings and interactions for <code>properties</code> array is a bit more complicated. For arrays, I like to have a table that enables the properties to be displayed / removed from the array. Above the table, I have an input group that allows new properties to be added to the array. An interesting piece to take note of as well is the ability to use the [<code>ngIf</code>](https://docs.angularjs.org/api/ng/directive/ngIf) directive to show the table only when the properties array actually has contents. Here is the full markup for managing the properties array:

```html
<div class="row">
    <div class="col-sm-6">
        <div class="input-group">
            <div class="input-group-addon">Add Property</div>
            <input ng-model="newProperty" class="form-control" />
            <div class="input-group-btn">
                <button class="btn btn-primary" ng-click="addProperty()">
                    <span class="glyphicon glyphicon-plus"></span>
                </button>
            </div>
        </div>
    </div>
</div>
<div class="row" ng-if="model.properties.length > 0">
    <div class="col-sm-6">
        <table class="table table-striped">
            <thead>
                <tr>
                    <th>Properties</th>
                    <th></th>
                </tr>
            </thead>
            <tbody>
                <tr ng-repeat="property in model.properties">
                    <td ng-bind="property"></td>
                    <td>
                        <button class="btn btn-danger btn-xs" 
                            ng-click="removeProperty(property)">
                            Remove
                        </button>
                    </td>
                </tr>
            </tbody>
        </table>
    </div>
</div>
```

All that's remaining for the data that will be sent to Web API is a button that invokes the <code>wmiSvc.queryWmi()</code> function that actually makes the call to the Web API method. Notice the use of [<code>ngClass</code>](https://docs.angularjs.org/api/ng/directive/ngClass) to manage the loading state of the button while it is waiting for the results to return.

```html
<button class="btn btn-success" ng-class="{disabled: loading}" ng-click="testQuery()">
    <span ng-if="loading">Loading...</span>
    <span ng-if="!(loading)">Query WMI</span>
</button>
```

Once the data has been returned from Web API, we want to be able to display the results. For this, I'm making use of my custom [<code>pagedContainer</code>](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Web/Scripts/app/core/pagedContainer.js) directive (also see the [<code>paged-container</code>](https://github.com/JaimeStill/PowerShellAPIFramework/blob/master/PowerShellAPIFramework.Web/Content/templates/paged-container.html) directive template) to paginate the results into a table. Also, like the <code>properties</code> table, <code>ngIf</code> is used to only show the results region when there are actually results in the model.

```html
<div ng-if="resultsModel.results.length > 0">
    <h3>Results</h3>
    <paged-container item-collection="resultsModel" paged-collection="pagedModel">
        <table class="table table-striped table-condensed">
            <thead>
                <tr>
                    <th ng-repeat="property in model.properties" ng-bind="property"></th>
                </tr>
            </thead>
            <tbody>
                <tr ng-repeat="result in pagedModel.results">
                    <td ng-repeat="propertyValue in result.propertyValues" ng-bind="propertyValue.value"></td>
                </tr>
            </tbody>
        </table>
    </paged-container>
</div>
```

With this template configuration, we know that the JavaScript code for the directive will need the following:

<pre>
scope.model = wmiSvc.queryModel
scope.resultsModel = wmiSvc.resultsModel
scope.pagedModel is a local scope object that will be used by paged-container to create the paginated results
scope.testQuery() will ultimately call wmiSvc.queryWmi()
scope.newProperty is a scope specific string used to bind to the new property input element
scope.addProperty() is a scope specific function for adding properties to the properties array
scope.removeProperty() is a scope specific function for removing properties from the properties array
scope.loading is a scope specific state variable used to manage the loading state of the testQuery() function
</pre>