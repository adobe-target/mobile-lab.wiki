|Level|Beginner|
|---|---|
|**Time**|**10 mins**|

Experience Targeting (XT) is valuable for defining rules that target a specific experience or content to a particular audience. Several rules can be defined in an activity to deliver different content variations to different audiences.

Imagine you have a travel app where your users can be in one of the three membership levels - Silver, Gold and Sapphire. We will now create an XT activity to show different experiences to users in different member levels. 

![mobile-l5-xt-story](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l5-xt-story.png)

### Step 1 :  Create your Target location for this activity

1a. Open Xcode and navigate to XTViewController.m. The next few steps are similar to what you did for the AB activity creation. 

![mobile-l5-xt-nav](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l5-xt-nav.png)

1b. Scroll down to the method with the name - (void)XTActivity. The code to create a Target Location is already in place. This snippet makes a call to the Target server and gets the content for that particular location. **All you have to do is uncomment. **

* Go to line #29 and delete "/*".
* Go to line #53 and delete "*/".

```Objective-C
    // Assign a random member level and reset user
    NSArray *levels = [NSArray arrayWithObjects: @"silver", @"gold", @"sapphire", nil];
    NSString *randomLevel = [levels objectAtIndex:arc4random()%[levels count]];
    NSLog(@"Your member level is %@", randomLevel);
    [ADBMobile targetClearCookies];
    
    // Set the member level as a mbox parameter
    NSDictionary *targetParams = [[NSDictionary alloc] initWithObjectsAndKeys:
                                  randomLevel, @"memberLevel",
                                  nil];
    
     // Here 'a1-mobile-xt' is the name of the location. This will show up in the content
     // location dropdown in the UI.

    // Replace a1 with your unique user number.

     ADBTargetLocationRequest* locationRequest = [ADBMobile targetCreateRequestWithName:@"a1-mobile-xt"
                                                                        defaultContent:@"Hello there!"
                                                                            parameters:targetParams];
    
    [ADBMobile targetLoadRequest:locationRequest callback:^(NSString *content){
        [self performSelectorOnMainThread:@selector(XTActivityChanges:) withObject:content waitUntilDone:NO];
    }];

```

1c. Here `a1-mobile-xt` is the name of the target location. Replace a1 with your unique user number. Use the same user number you used for the AB activity. 

![mobile-l5-change-usernumber](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l5-change-usernumber.png)

