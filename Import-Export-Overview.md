Export & Import of lists are possible via [CSV Files](https://en.wikipedia.org/wiki/Comma-separated_values).  

### Multi-List format  
We are using a special delimiter for allowing to export/import multiple Lists in one file.  
This special delimiter is defined as `TABLE\,//INFO,//START//` followed by `List Name,Column A Name, Column B Name`.
Example:
```CSV
TABLE\,//INFO,//START//
Test Table,English,German
Stuhl,Chair,Tip

...
```