# Presets
Presets are taken from the [CSV lib]()
The following presets are available:

### Default
Standard comma separated format, as for [RFC4180](tools.ietf.org/html/rfc4180) but allowing empty lines.  
* Delimiter: ','  
* Quote: '"'  
* Record Separator: "\r\n"  
* Ignore Empty Lines: true

### Excel
Excel file format (using a comma as the value delimiter).  
`Default` and
* Ignore empty lines: false
* Allow missing column names: true

### RFC4180
Format according to [RFC4180](tools.ietf.org/html/rfc4180).
* Delimiter: ','  
* Quote: '"'  
* Record Separator: "\r\n"  
* Ignore Empty Lines: false

