|Level|Beginner|
|---|---|
|**Time**|**15 mins**|

Now that you have a good understanding of how Target works, let's go ahead and create our first A/B test. 

We are going to create a test where we will show 3 different coupon codes and see which one results in a higher conversion rate. 

![mobile-l3-abtest-story](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-abtest-story.png)

### Step 1 : Create your Target location

1a. Open Xcode and navigate to ABViewController.m

![mobile-l3-navigate](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-navigate.png)

1b. Scroll down to the method with the name - (void)ABActivity. The code to create a Target Location is already in place. This snippet makes a call to the Target server and gets the content for that particular location. All you have to do is uncomment the code. 

* Go to line #28 and delete "/*".
* Go to line #47 and delete "*/".

Your method should now look as below

`- (void)ABActivity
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
    
}`








### Step 2 : Create your A/B test in the Target UI