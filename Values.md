Feature:
* String (extension)
* Double (extension)

## String
If you have localizable.string, you can use this function to parse.
```
func toNSL() -> String

// example
/// localizable.string
// "hello" = "Hello" (en)
// "hello" = "你好" (zh-TW)
print("hello".toNSL()) // Hello (under en)
print("hello".toNSL()) // 你好 (under zh-TW)
```

## Double
Rounding to desire digits after point.
```
func rounding(_ decimal: Int) -> Double

// example
let d = 3.1415926535
print(d.rounding(3)) // 3.141
print(d.rounding(5)) // 3.14159
```