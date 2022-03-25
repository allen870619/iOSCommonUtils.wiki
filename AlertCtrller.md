# AlertCtrller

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