# My notes on iOS development
Currently 08/29/15 I am completing the iOS 9 complete course from Udemy. The instructor makes the material very straightforward and digestible. Secondly, I am finding iOS development very fun. I think the main reason is the fact that you can see actionable output in a more user centric way. In short, no need to do html, css, and swift programming to see interactive results. So, far the Xcode environment and playground areas are big winner. 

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