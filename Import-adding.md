In PE-bear, you can add a new import to the import table automatically or manually. The automated way is recommended, as it is much simpler, but you may also go the manual way if you want to have more control over the full process.

## Adding imports via wizard

PE-bear comes with a convenient wizard with the help of which you can add multiple imports just in few clicks. You can find it on the panel under the "Imports" tab.

![](img/add_import/add_import_wizard.png)

How it works:

https://github.com/user-attachments/assets/4c30a010-6623-40bf-ac91-0e429d7b29a8

## Manual import adding

If you wish to have a full control over the import adding process, you can also choose to do it manually, following this small tutorial.

#### Step 1 - Make a space by adding a new section

_In order to accommodate a new record, the Import Table needs to have sufficient free space at the end. Usually this is not the case. That's why the first step will be to move the table into a new location. Firstly, we will create a section where we want to move our table._

Right click on the PE tree view, and select from a menu option of adding a new section.

![](img/add_import/step1.png)

#### Step 2 - Copy the RVA of the new section

![](img/add_import/step2.png)

#### Step 3 - Move the table into the new section

![](img/add_import/step3.png)

#### Step 4 - Add a new library record

_Now, since the table can accommodate a new record, we are free to add it._

Click 'Add new library' to add a new record:

![](img/add_import/step4.png)

#### Step 5 - Fill the RVAs in the new record

_Before we will be able to fill the information in, we need to manually define where in the PE we want to store it, by pointing to appropriate RVAs._

Fill the new record by valid RVAs[*] pointing to an empty space within the PE, sufficient to fit the appropriate element in. At least NameRVA and FirstThunk must be filled:

![](img/add_import/step5.png)

*-before edit, make sure that "Follow on click" is disabled - otherwise PE-bear will attempt to follow the invalid address, and you will be blocked from editing the field:

![](img/add_import/step5-a.png)

#### Step 6 - Type a library name

![](img/add_import/step6.png)

#### Step 7 - Add a function to the new library

When you filled FirstThunk you can add new function. Select the library and click 'Add a function to the library'. 

![](img/add_import/step7-a.png)

A new record will appear - start by filling the thunk.

![](img/add_import/step7-b.png)

#### Step 8 - Fill the new import's name

If you want to import by name, you must fill the thunk by valid RVA. 

![](img/add_import/step8-a.png)

![](img/add_import/step8-b.png)

Then, fill the function name

![](img/add_import/step8-c.png)
