**Introduction**  
Keywords are implemented to describe independent action sequences, which can be multiply called by various scenarios within feature or even from other features(keyword scope is not currently restricted). They allow users to add custom steps without changing step definitions, and hence simplify test modification and support.

Keywords are specified by use of `GivenProcedure` annotation.
``` gherkin
GivenProcedure: empty the Recycle Bin
   When select "Recycle Bin" on Desktop
   And right-click selected element
   And click list item "Empty Recycle Bin"
```
To run specified sequence, you should use its name among scenario steps.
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
Keyword "permanently delete file" accepts argument file_name. You can specified argument names after keyword name, followed by word `With`, and separate them with commas. Writing steps, you can access actual argument value by use of angular dotation, just like &lt;variable&gt; in Scenario Outline.
``` gherkin
GivenProcedure: rename folder With old_name, new_name
   When select folder "<old_name>"
   And right-click selected element
   ... 
```

 