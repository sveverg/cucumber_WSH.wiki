#### Step errors  
Any step can return value `false`, indicating, that something went wrong during its execution.
``` javascript
if(button('Confirm').isActive()){
   // code goes here
}else return false; // button should be active
```
False, returned by Then step, is construed as step failure, which almost doesn't affect further scenario execution. However, false return of action (Given or When) step considered  to be a step error. There are also special blocks, e.g. [keywords](https://github.com/sveverg/cucumber_WSH/wiki/Keywords), inside which even failed Then step produces error, they are called **critical blocks**.

Step errors interrupt execution of a whole scenario, where they appeared. Their rise produces messages in feature reports like:  
> Raised step error: Action step "When failed step" failed.  

#### Finally
Scenario can produce various objects like tables, entries, sessions and open windows in tested application. Not being removed, they can disturb execution of the following steps. You can eliminate them, using specialized sentences at the end of every scenario, but in the case of step error these steps will never be executed. To solve a problem, basic Gherkin was extended with a new kind of section called Finally.

Finally section is described by use of the same-name annotation:
``` gherkin
Scenario: test basic table operations
   Given table with name "Table1"
   | name | age | occupation | salary |
   ...
Finally:
   When remove table "Table1"
   Then should be no opened tables 
```
It can contain both When and Then steps, proposed to return tested application to any initial state and check it was really managed. Finally section is critical, failed checks cause **section errors** and interrupt Feature execution.

**When definitely Finally section (not) called**  
Finally steps are supposed to eliminate entities, created by Given steps during description of the initial context. So if Given section of scenario was successfully executed, Finally is also executed regardless of further errors. However, if Given section failed with error, fortune of Finally becomes obscure (basicly it shows, that there is something very wrong with tested program). Currently, in such situation Finally steps are ignored.