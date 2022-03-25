Features:
* UIColor (extension)
* UIImage (extension)
* UIView (extension)
* ViewUtils (class)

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

## UIView
Round corner for assign corner.
```
func roundCorners(_ radius: CGFloat, corners: CACornerMask)

// corners will be
CACornerMask(arrayLiteral: Elements...)
// elements
.layerMinXMinYCorner // topLeft
.layerMaxXMinYCorner // topRight
.layerMinXMaxYCorner // bottomLeft
.layerMaxXMaxYCorner // bottomRight
```

Turn UIView to UIImage
```
func toImage() -> UIImage
```

## ViewUtils
For getting screen width, height and safeAreaInsets
```
public static var screenWidth: CGFloat { get }
public static var screenHeight: CGFloat { get }
public static var safeAreaInsets: UIEdgeInsets { get }
```

