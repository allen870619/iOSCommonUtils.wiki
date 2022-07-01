# Keyboard shifter
## Usage
This is a open class inherits UIViewController.
### Shift mode
* If your view is align to safeArea, set shiftMode to **.safeArea**. **.kbHeight** is also a nice choice.
* If align to superview (whole frame), set shiftMode to **.absolute** (NOT RECOMMENDED)
* Fixed space will be **.kbHeight**

If the inputView is under scrollView, you must set ScrollView
```swift
setKbScrollView(_ view: UIScrollView)
```

### Steps
All method's shift space are the height of the range been covered by keyboard + 16. (except **.kbHieght**)

shift = (covered height) + 16 + moreOffset(default 0)
```
1. Set desire shift mode.
2. Set target view
- absolute, safeArea: set when inputView begin edit
- kbHeight: no need to do anything.
(optional) Set ScrollView if it's under scrollView
3.(optional) Set moreOffset (default = 0)
```
\* Recommended to use safeArea or kbHeight instead of absolute

## Example
```swift
import UIKit
import iOSCommonUtils

class ViewController: KBShifterViewController{
    @IBOutlet weak var textField: UITextField!

    override func viewDidLoad() {
        super.viewDidLoad()
        textView.delegate = self

        // If using scrollView, add below code
        // setKbScrollView(scrollView) 

        shiftMode = .safeArea
    }
}

/**
This part is only for absolute and safeArea
*/
extension ViewController: UITextFieldDelegate{
    func textFieldDidBeginEditing(_ textField: UITextField) {
        setKbTargetView(textField)
    }
}
```