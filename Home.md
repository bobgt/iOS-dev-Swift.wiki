Welcome to the iOS-dev-Swift wiki!



## IB Outlet
 ****


IB Outlet is used to reference the UI `Objects` in the **Main** Storyboard file or the Interface Builder (IB). It is where you change the properties of the `UIImageView` programmatically when the `viewDidLoad` function is called upon App launch.

NOTE: You can also manually change the properties of the UIIMageView Object through the Attributes Inspector in Xcode. Select the UI Object and open the Inspector pane in Xcode - the right hand panel. 

**Then why use IB Outlets?**

To push remote updates to already released apps. 

To insert an IB Outlet from the Main Storyboard file to the code file, ViewController.swfit, select the UI Object, hold control button and drag to the code file by opening the assistant editor next to the Main ViewController. 


## About Constraints [July 27, 2023] 

Use constraints to adjust the UI elements for different orientations and devices. 


https://github.com/bobgt/iOS-dev-Swift/assets/36563110/b1186f5d-4275-4f22-9546-a25e9efaa937

In the video, the iPhone orientation changes from Portrait to Landscape. But the UI elements do no render well or do not adjust when the view is changed to landscape mode. 

To solve this orientation adjustment, use various constraints available in Xcode to make the app flexible, to adapt to different orientations without breaking the view. 


### Pinning  
![Adding Constraints](https://github.com/bobgt/iOS-dev-Swift/assets/36563110/d2119210-8265-4602-b97e-7e24f76c0365)



### Alignment

### Aug 11 Learning and Notes

