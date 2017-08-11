You can define your custom column by calling method Columns.Add in your Grid class. For example:
````cs
Columns.Add(o => o.Customers.CompanyName)
                .Titled("Company Name")
                .Sortable(true)
                .SetWidth(220);
````
Method Titled int this case setup the column header text, if you do not setup this, Grid take the name of property (CompanyName).

Also you can call 'Insert' method if you want to add column at specified position:
````cs
Columns.Insert(0, o => o.Customers.CompanyName)
                .Titled("Company Name")
````
You can construct the displaying value:
````cs
Columns.Add(o => o.Employees.LastName)
                .Titled("Employee")
                .RenderValueAs(o => o.Employees.FirstName + " " + o.Employees.LastName)
````
## Not connected columns

Sometimes you need to add column, that renders some content, but don't have a base model property (for sorting, filtering). In this case you need to use empty contructor of Add method to create column:
````cs
Columns.Add().RenderValueAs(model => "Item " + model.Id);
````
When you create not connected column - you must specify RenderValueAs method to specify which content will be render in this column. Also sorting and filtering will not works in this columns.

## Hidden columns

By default all columns adding to the grid are visible. If you want, that column not displaying in the grid view - specify that in the Add method:
````cs
Columns.Add(o => o.Id, true);
````
In this case you will not see this column, but you can get values at the client side (javascript). Note: you can't sort hidden columns.

## Sorting

If you want to enable sorting of your column - just call Sortable(true) method of added column:
````cs
Columns.Add(o => o.Employees.LastName)
                .Titled("Employee")
                .Sortable(true);
````
Sorting will be implemented by field that you specify at the Add method (o.Employees.LastName).

If you pass the ordered collection of items in the Grid constructor and want to display this by default - you want to specify the initial sorting options:
````cs
Columns.Add(o => o.OrderDate)
                .Titled("Date")
                .Sortable(true)
                .SortInitialDirection(GridSortDirection.Descending);
````

## Auto generating columns

This feature of Grid.Mvc provides functionality to automatically creates columns from public properties of your model class.

To do this you need to call AutoGenerateColumns method of Grid<T> class or Grid html helper. After that Grid.Mvc adds columns for each public property:
````cs
@Html.Grid(Model).AutoGenerateColumns()
````
If you want to exclude some properties from auto generation or customize his properties, you need to use Data annotations (please see Data annotations)