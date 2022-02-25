# -Manor DB Documentation-
---

## **Column Types:**
> the Data Types Supported by this database manager.
<table>
   <thead>
      <tr>
         <th> <b>Column Type</b></th>
         <th> <b>Summary</b> </th>
         <th> <b>Value Type</b> </th>
         <th> <b>Default Value</b> </th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>Primary Key</td>
         <td>A unique identifier for the row of the table.</td>
         <td>string</td>
         <td>`null`</td>
      </tr>
      <tr>
         <td>Text</td>
         <td>A String of text.</td>
         <td>string</td>
         <td>`null`</td>
      </tr>
      <tr>
         <td>Numerical</td>
         <td>Any number value.</td>
         <td>double</td>
         <td>`null`</td>
      </tr>
      <tr>
         <td>Integer</td>
         <td>A number value without a fractional component.</td>
         <td>int</td>
         <td>`null`</td>
      </tr>
      <tr>
         <td>Bool</td>
         <td>A true or false value.</td>
         <td>bool</td>
         <td>`false`</td>
      </tr>
      <tr>
         <td>SubTable</td>
         <td>A value containing table data with a structure that is tied to the column.</td>
         <td>Dictionary&lt;int,&lt;string,dynamic>></td>
         <td>`{}`</td>
      </tr>
      <tr>
         <td>Foreign Key Reference</td>
         <td>A value tied to the primary key in the row of another referenced main table (in the mdb file) that is defined upon column creation. cells of this column provide a dropdown menu of primary keys in the table referenced.</td>
         <td>string</td>
         <td>`null`</td>
      </tr>
      <tr>
         <td>Parent SubTable Foreign Key Reference</td>
         <td>A value tied to the primary key in the row of subtables at or above the the column within the same dictionary branch. cells of this column provide a dropdown menu of primary keys in the subtable referenced.</td>
         <td>string</td>
         <td>`null`</td>
      </tr>
      <tr>
         <td>Auto Table Constructor Script</td>
         <td>A script which defines a table's columns that is used by the "Auto Table Constructor Script Receiver" column type to construct a subtable structure. <a href = "Auto-Table-Constructor-Scripts">additional info here</a></td>
         <td>string</td>
         <td>`null`</td>
      </tr>
      <tr>
         <td>Auto Table Constructor Script Receiver</td>
         <td>A subtable structured from another table's "Auto Table Constructor Script" column cell data. <a href = "Auto-Table-Constructor-Scripts">additional info here</a></td>
         <td>Dictionary&lt;int,&lt;string,dynamic>></td>
         <td>`{}`</td>
      </tr>
   </tbody>
</table>


## **Table Management:**
> right click the table's tab for options that alter tables, these options are listed here.

* **Bookmark Table:** this option allows you to add a colored line at the top of the tab's text to increase its visibility if you have a lot of tables to sift through.

* **Rename Table:** Alter the name of the table. (This will also alter the Foreign Key Reference columns that are linking to the table to use the new name entered.)


## **Column Management:**
> right click the column header for options that alter columns, these options are listed here. (this is not accessible to columns that are read-only indicated by a blue column header.)
* **Shift Column Left:** Shifts the column to the left in the display order.
* **Shift Column Right:** Shifts the column to the right in the display order.
* **Rename Column:** Alter the name of the column.
* **Delete Column:** Erases the column and all of its data.
* **Adjacent Column Disabler Settings:** [info here](#adjColDis)

## **Row Management:**
> right click the row for options that affect rows, these options are listed here. (this is not accessible to rows that are read-only indicated by a blue row header.)
* **Shift Row Up:** Shifts the row up in the table.
* **Shift Row Down:** Shifts the row down in the table.
* **Delete Row:** Deletes the row and its data.
* **Insert Row:** Creates a new row above at the selected row's index.
* **Duplicate Row:** Duplicates the row and inserts it above at the selected row's index (this does not duplicate Primary Key Data).

## **Restrictors:**
> Restrictors are features that can be used to minimize mistakes when writing to your database through restrictions imposed via the editor.

* **Subtable Single Row Restriction:** If your subtable column data functions more as a folder rather than a list, you can restrict the subtable column's data to a single row to indicate this. (it will appear as an additional option in the dropdown menu that appears when right clicking the subtable's column header.)

* **<a name="adjColDis">Adjacent Column Disabler:</a>** You can clarify columns that aren't meant to be filled out at the same time in the same row by restricting a column to disable itself when another column at the same row contains data. (this is accessible from the dropdown menu that appears when right clicking the column header)

> **Adjacent Column Disabler Example:**
Say you want each row to represent a single object in a character's default inventory but "items" and "equipment" are derived from distinct tables, So you'll be defining two distinct columns for these foreign key references but you only want one of these columns to be filled out per row and not both. Now you can enforce only one of these columns being filled, while two columns are tied together by their ColumnDisablers array, if either column in a row is filled with data the cell for the other unfilled column in that row will be disabled. This works for all column types.
![disabler](https://user-images.githubusercontent.com/34152090/91384354-3326e180-e7e3-11ea-91c9-a4fda34dc5ca.gif)
<table>
   <thead>
      <tr>
         <th> <b>Column Type</b></th>
         <th> <b>Condition for cell to Count as "Filled"</b> </th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>Primary Key/Text/Auto Table Constructor Script/Numerical/Integer/Auto Table Constructor Script</td>
         <td>The cell contains any data.</td>
      </tr>
      <tr>
         <td>Foreign Key Reference/Parent Subtable Foreign Key Reference</td>
         <td>The cell has a non-blank key selected.</td>
      </tr>
      <tr>
         <td>Bool</td>
         <td>The cell is ticked (true).</td>
      </tr>
      <tr>
         <td>SubTable/Auto Table Constructor Script Receiver</td>
         <td>The cell contains one or more rows.</td>
      </tr>
   </tbody>
</table>



## **File Regex Reference Table:**
A "File Regex Reference Table" can be built when creating a new table and selecting the "File Regex Reference Table" Table Type.
The table references its row data from an external file that is defined via the "Regex Reference Table Constructor Editor". It is opened via the "Edit Regex Reference Table Constructor" button in the top menu bar while the table is selected and contains instructions on how to use it. These tables will automatically update to changes in the file(s) they reference upon opening the `.mdb` file they are contained in.

![Constructor Table](https://user-images.githubusercontent.com/34152090/149901294-99e5fda0-29f8-40d1-8889-e9e9a177c2ea.gif)


## **Other Functionality:**

* **Hide/Unhide Columns:** this feature can be used to hide/minimize columns and better see the columns you want to edit if you have a wide and shallow data model that stores many columns across one row. With this feature, there's no need for unnecessary categorization just so the data can be more easily viewed in the editor (this is only for the main table columns and not for subtables).


* **Convert Numeric Columns To Integer Columns and vice versa:** in the dropdown menu accessed by right clicking the column header, the option to convert the column type to Numeric exists for Integer Columns and the option to convert the column type to Integer exists for Numeric Columns.

* **Append File:** under the "File" dropdown in the top menu bar, the "Append File" adds non-conflicting tables from a selected file to the currently loaded database.

## **Accessing The Database:**

All data regarding your row entries is stored within the MDB file's main table name `Database[*tableName*]["@RowEntries"][*index*]` and from there that row's column entries are accessed via `[*columnName*]` . If that data is a ```SubTable``` or ```Auto Table Constructor Script Receiver```, its row data is accessed in the same fashion through `[*index*]`.

## **Installation:**
For those unfamiliar with WinForms:

You will need to download [Visual Studio](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=17) and through the installer, you'll need to select the `.Net desktop development` checkbox under the "Workloads" tab (if you have visual studio already, you can re-run the installer to modify the workloads of existing installations).
![Net workload](https://user-images.githubusercontent.com/34152090/150627058-da2f181b-913b-4a3e-8d9a-665c35c1cfb6.PNG)

Download the master branch here: https://github.com/KnightNine/ManorDB/archive/refs/heads/master.zip

Then upon opening the project's MDB.sln file (within the MDB folder) with visual studio, follow these steps to create the executable file:
1. right click the "Manor DB" project in the solution explorer and select "properties" from the dropdown.
2. select the build tab within the properties section.
3. modify the directory you want the executable to be located (it is recommended to create a new folder for the built project's files).
4. press the "build" option then select "build solution" from the dropdown.

![building](https://user-images.githubusercontent.com/34152090/150627655-96ec54a7-d223-4b18-8692-0ae4408dd002.PNG)

And there you have it, the project should be located in the desired directory.

#### Note:
 You can open a file with the MDB executable and the file will load upon startup. (You should set MDB as the default application to open .mdb files with)

## **Misc Notes:**
* The main tables are currently stored in alphabetical order and will reorder themselves upon reloading the database.

* The data is unindented which I've found might affect other json deserialization methods, so you can use https://json-indent.com/ to indent the data for that or just to view the database.

* the word "Reference" is misspelled as "Refrence" across the code and I never bothered to fix it yet. There are likely other misspellings I'm yet to be aware of.
