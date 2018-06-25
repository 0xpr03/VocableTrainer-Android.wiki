**Note**:
This site only documents a specific way of Vocabletrainer to note down list data.  
It does not cover different [CSV Formats](CSV-Format) which is the data layout that's in use.

Export & Import of lists are possible via [UTF8](https://en.wikipedia.org/wiki/UTF-8) encoded [CSV Files](https://en.wikipedia.org/wiki/Comma-separated_values).  

You can create and edit such files manually via any spreadsheet program (for example LibreOffice Calc) via export to CSV.


## Full example
![calc view](https://github.com/0xpr03/VocableTrainer-Android/blob/docs/docs/calc_format.png)  
Exported as CSV [File](https://github.com/0xpr03/VocableTrainer-Android/blob/docs/docs/example_full.csv):
```text
TABLE\,//INFO,//START//,
Test Table 1,German,English,
Stuhl,Chair,something to sit on,
TABLE\,//INFO,//START//,
Test Table 2,German,English,
run,fahren/laufen/rennen/arbeiten,using your legs,"ran, run"
drive,fahren,mit dem auto,"drove, driven"
```
On import:  
![import of csv](https://github.com/0xpr03/VocableTrainer-Android/blob/docs/docs/example_full_import.png)  
In Editor (Test Table 2)  
![test table 2 in editor](https://github.com/0xpr03/VocableTrainer-Android/blob/docs/docs/example_full_editor.png)

## Multi/Single list notation

### Raw Data format
A plain CSV file of vocable entries in order of `A | B | Tip`. Tip being optional.

#### Example:
```CSV
Stuhl,Chair,My Tip
Zahl,Number
Hähnchenflügel,buffalo wing,edible
...
```

### Multi-List format  
A special delimiter is used in voc. trainer to allow export/import of multiple lists into one file.  
This special delimiter is defined as `TABLE\,//INFO,//START//` followed by `List Name,Column A Name, Column B Name`.

#### Example:
```CSV
TABLE\,//INFO,//START//
Test Table,German,English
Stuhl,Chair,My Tip
...
TABLE\,//INFO,//START//
Another Table, A, B
A, A, Tip
B, B, Tip
...
```

### Single-List Format
The same as multi-list, except there's only one list specified in the CSV data.

#### Example:
```CSV
TABLE\,//INFO,//START//
Test Table,German,English
Stuhl,Chair,My Tip
...
```

## N:N Vocable notation
VTA supports N:N vocable, one vocable, multiple meanings.  
Per default `/` is the delimiter for meanings and `\` the escape char.  
See options in the custom format dialog.
