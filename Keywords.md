**Introduction**  
Keywords are implemented to describe independent action sequences, which can be multiply called by various scenarios within feature or even from other features(keyword scope is not currently restricted). They allow users to add custom steps without changing step definitions, and hence simplify test modification and support.

Keywords are described by use of `GivenProcedure` annotation.
``` gherkin
GivenProcedure: empty the Recycle Bin
   When select "Recycle Bin" on Desktop
   And right-click selected element
   And click list item "Empty Recycle Bin"
```
To run action sequence, specified for keyword, you should call keyword name among scenario steps.
``` gherkin
Scenario: check Recycle Bin image changes
   Given empty recycle bin
   And folder "folder1" on Desktop
   When delete "folder1"
   And empty the Recycle Bin
   Then selected element should have image "empty_recycle_bin"
   ...
```
Nested keyword calls are also possible.
``` gherkin
GivenProcedure: permanently delete file With file_name
   When delete <file_name>
   And empty the Recycle Bin
```
Keyword "permanently delete file" accepts argument file_name. You can specify argument names after keyword name, followed by word `With`, and separate them with commas. Writing steps, you can access actual argument value by use of angular notation, just like &lt;variable&gt; in Scenario Outline.
``` gherkin
GivenProcedure: rename folder With old_name, new_name
   When select folder "<old_name>"
   And right-click selected element
   ... 
```
To pass some values to the keyword, you should specify a Data Table after keyword-running step. Table can have several rows, which means keyword actions will be executed several times.
``` gherkin
Scenario: rename some folders
   When rename folder
   |old_name|new_name|
   |folder1 |Folder1 |
   |folder2 |Folder2 |
   ...
```

**Particularly about arguments**  
In previous example, names of table columns are not required to match names of keyword arguments.
Table can also be written like that:
``` gherkin
   When rename folder
   |  name1 |  name2 |
   |folder1 |Folder1 |
   |folder2 |Folder2 |
```
In this case arguments possess values from the table accordingly to their order.

However, you can for brevity omit argument names in keyword description. In that case notation &lt;old_name&gt; in keyword requires column old_name in DataTable, otherwise an error will happen.
``` gherkin
GivenProcedure: rename folder
   When select folder "<old_name>"
   And right-click selected element
   ... 
Scenario: rename some folders
   When rename folder
   # names taken exactly from keyword steps
   |old_name|new_name|
   |folder1 |Folder1 |
   |folder2 |Folder2 |
   ...
```