## **Scripting Within The Auto Table Constructor Script Column:**
how a table structure is defined via Auto Table Constructor Script is as follows:
this is how to define each type of column, the column name must be between ```<>```, and columns must be separated by commas ",":

* **Text:** ```<column_name>:T```
* **Numerical:** ``` <column_name>:N ```
* **Integer:** ``` <column_name>:I ```
* **Subtable:** ``` <column_name>:S:{...internal_column_script_structure...} ```
* **Bool:** " ``` <column_name>:B ```
* **Foreign Key Refrence:** ``` <column_name>:F:<refrenced_table_name> ```

---

* To add a single row restriction to a constructed table or sub-table, add a hashtag "#" at the beginning of the script (there cannot be spaces before this hashtag) (this works within constructed subtables by adding the hashtag right after the first curly brace)

* Any spaces before or after the column names and type shorthand are trimmed so there's no need to worry about spacing,
          so ```  <Bool Column>  : B  , ...``` will correct to ```<Bool Column>:B,...```

* A red outline will appear over cells with scripting errors, and a popup that will warn the user of errors within the script will appear after a cell's data has been updated. 


### **Example:** 

```# <Bool Column>:B, <Subtable Column>:S:{<Sub Bool Column>:B,<Sub Text Column>:T }, <Text Column>:T, <Foreign Key Refrence Column>:F:<My Table Name>```


## **Setting Up The Script And Script Receiver Columns:**

1. The "Auto Table Constructor Script Column" must be within the main table and a "Primary Key Column" must exist within the same table. Only one Auto Table Constructor Script Column can exist per table.

2. The "Auto Table Constructor Script Receiver Column" must link to a "Foreign Key Reference Column" that exists within the same table. Cells of the "Auto Table Constructor Script Receiver Column" will use the primary key value within linked "Foreign Key Reference Column" cell at the same row to reference the script column data that exists at the same row as the Primary Key being referenced.

So...  "Auto Table Constructor Script Receiver Column" > "Linked Foreign Key Reference Column" > "Table Being Referenced By Foreign Key Reference Column" > "Row Being Referenced by Primary Key Selected Within Linked Foreign Key Reference Column" > "Auto Table Constructor Script Column Data At Said Row"


Here's an example of the setup in action:
![Script and Receiver](https://user-images.githubusercontent.com/34152090/149909825-8119356e-492c-48aa-871c-c4f99b811776.gif)

