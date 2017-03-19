|Level|Beginner|
|---|---|
|**Time**|**15 mins**|

Now that you have a good understanding of how Target works, let's go ahead and create our first A/B test. 

We are going to create a test where we will show 3 different coupon codes and see which one results in a higher conversion rate. 

![mobile-l3-abtest-story](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-abtest-story.png)

### Step 1 : Your unique user number

Make sure you know your unique user number. Your unique user number is on the paper on your work station. If you don't have one, please inform the instructor or one of the teaching assistance. 

### Step 2 : Create your Target location

2a. Open Xcode and navigate to ABViewController.m

![mobile-l3-navigate](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-navigate.png)

2b. Scroll down to the method with the name - (void)ABActivity. The code to create a Target Location is already in place. This snippet makes a call to the Target server and gets the content for that particular location. **All you have to do is uncomment the code.**

* Go to line #28 and delete "/*".
* Go to line #47 and delete "*/".

Your method should now look as below

```Objective-C
- (void)ABActivity
{
    
    // Here 'a1-mobile-ab' is the name of the location. This will show up in the content
    // location dropdown in the Target UI.

    // Replace a1 with your unique user number.
    
    ADBTargetLocationRequest* locationRequest = [ADBMobile targetCreateRequestWithName:@"a1-mobile-ab"
                                                                        defaultContent:@"Hello there!"
                                                                            parameters:nil];
    
    [ADBMobile targetLoadRequest:locationRequest callback:^(NSString *content){
        NSLog(@"⚡️Response from Target --- %@ ⚡️", content);
        
        // It is typically a bad practice to run on the main thread! This is just for the sample app.
        // In your production app, get this content asyncronously before the view is rendered so that the end
        // user won't see a flicker when new content is inserted or replaced.
        [self performSelectorOnMainThread:@selector(ABActivityChanges:) withObject:content waitUntilDone:NO];
        
    }];
    
}
```

2c. Here `a1-mobile-ab` is the name of the target location. **Replace a1 with your unique user name.** 

![mobile-l3-replace-user-number](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-replace-user-number.png)

2d. Hit **Cmd + S** to save the file.

### Step 3 : Create your A/B test in the Target UI

3a. Go to the Target UI. 

3b. Click the blue 'Create Activity' button and then select A/B Test

![mobile-l3-create-ab](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-replace-create-ab.png)

3c. Select the 'Form' option and click Next
![mobile-l3-select-form](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-select-form.png)

3d. Rename your activity. Prefix your activity with your user number followed by L4206. (Eg: K7-L4206 AB Test). ** Since all participants are using the same account, it is very important to add the prefix (Eg : K7-L4206) to all your activities**

![mobile-l3-rename-activity](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-rename-activit.png)

3e. 