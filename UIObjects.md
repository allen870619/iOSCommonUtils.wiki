Features:
* UIColor (extension)
* Images (extension)

## UIColor
Turn hex color to UIColor
```
// format: 0xAEAEAE
static func rgbToUIColor(_ rgbValue: Int) -> UIColor
```

## UIImage
Resize UIImage
```
func resizeImage(_ maxEdgeLength: CGFloat) -> UIImage
```
\* It will return original file if src smaller then desired size. 
