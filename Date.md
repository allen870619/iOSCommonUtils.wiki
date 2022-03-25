Two feature included.
* DateUtils (class)
* Date (extension)

## DateUtils
```
// format: yyyy-MM-dd
public static func strDateToDate(_ str: String)->Date 

// format: yyyy-MM-dd HH:mm:ss
public static func strDateTimeToDate(_ str: String)->Date 

// format: yyyy-MM-dd HH:mm:ss'.'SSS
public static func strDateTimeMSToDate(_ str: String)->Date 

// format: yyyy-MM-dd'T'HH:mm:ss'.'SSSSSS'Z'
public static func strSqlToDate(_ str: String)->Date 

---

// get total days of month
public static func daysInMonth(year: Int, month: Int) -> Int
```

## Extension
```
// get str date
func toDateString()->String //yyyy-MM-dd
func toDateTimeString()->String //yyyy-MM-dd HH:mm:ss

// All variables are get-only
var year
var month
var day
var daysInMonth
```