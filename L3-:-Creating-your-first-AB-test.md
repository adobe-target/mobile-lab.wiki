|Level|Beginner|
|---|---|
|**Time**|**15 mins**|

Now that you have a good understanding of how Target works, let's go ahead and create our first A/B test. 

We are going to create a test where we will show 3 different coupon codes and see which one results in a higher conversion rate. 

![mobile-l3-abtest-story](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-abtest-story.png)

### Step 1 : Create your Target location

1a. Open Xcode and navigate to ABViewController.m

![mobile-l3-navigate](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-navigate.png)

1b. Scroll down to the method with the name - (void)ABActivity. The code to create a Target Location is already in place. This snippet makes a call to the Target server and gets the content for that particular location.








### Step 2 : Create your A/B test in the Target UI