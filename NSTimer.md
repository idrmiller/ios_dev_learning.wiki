# NSTimer

### NSTimer


### Stop Watch App
The plan is to cover various topics to initially include.
* Navigation bars top and bottom
* Timers -- NSTimer()

**NSTimer()**
The goal of this lesson is to build a stop watch using NSTimer() api:
[Apple Docs Info](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSTimer_Class/#//apple_ref/occ/clm/NSTimer/scheduledTimerWithTimeInterval:target:selector:userInfo:repeats:)

```Swift
timer = NSTimer.scheduledTimerWithTimeInterval(<#T##ti: NSTimeInterval##NSTimeInterval#>, target:   <#T##AnyObject#>, selector: <#T##Selector#>, userInfo: <#T##AnyObject?#>, repeats: <#T##Bool#>)
```
* time interval - the time that passes before the event is fired
* target - is the object we are working within the view controller, to access it we need to use self.
* selector - function or method we want to run once the timer its the time interval
* userinfo - additional user info