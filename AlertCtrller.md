Contains three kinds of AlertVC:
* hintAlert
* waitingAlert
* progressAlert

## hintAlert
```
public static func hintAlert(title: String,
                                 message: String? = nil,
                                 preferredStyle: UIAlertController.Style = .alert,
                                 negText: String? = nil,
                                 posText: String? = nil,
                                 posAction: ((UIAlertAction) -> Void)? = nil) -> UIAlertController
```
This is for true/false hint alertVC.

If negText/posText are nil, the selection won't appear.

## waitingAlert
```
public static func waitingAlert(title: String,
                                    animation: AnimationView? = nil,
                                    traitStyle: UIUserInterfaceStyle = .light) -> UIAlertController
```
Using Lottie AnimationView for waiting animation.

If animation is nil, it will use default animation.

## progressAlert
```
public static func progressAlert(title: String,
                                     message: String? = nil,
                                     initVal: Float = 0)-> CustomProgressAlert
// CustomProgressAlert inherits UIAlertController
```
For loading progress indication.

Set color, value by using below functions:
```
CustomProgressAlert().progressVal = {get set} // Float

CustomProgressAlert().progressColor = {get set} // UIColor?
```