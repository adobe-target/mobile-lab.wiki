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

After you delete line #28 and #47, your method should look like this

![mobile-l3-uncommen-method](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-uncomment-method.png)

2c. Here `a1-mobile-ab` is the name of the target location. **Replace a1 with your unique user number.** 

![mobile-l3-replace-user-number](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-replace-user-number.png)

2d. Hit **Cmd + S** to save the file.

### Step 3 : Create your A/B test in the Target UI

3a. Go to the Target UI. 

3b. Click the blue 'Create Activity' button and then select A/B Test

![mobile-l3-create-ab](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-create-ab.png)

3c. Select the 'Form' option and click Next

![mobile-l3-select-form](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-select-form.png)

3d. Rename your activity. Prefix your activity with your user number followed by L4206. (Eg: K7-L4206 AB Test). 

****
![](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/icon-warning.png) Since all the participants are sharing the same account, it is very important to add the prefix (Eg: K7-L4206) to all your activities
****

![mobile-l3-rename-activity](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-rename-activity.png)

3e. Select or type your location in the box. If your location isn't showing up in the dropdown, that is alright. 

![mobile-l3-type-location](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-type-location.png)

3f. Click on the small arrow after 'Default Content' and select 'Change Offer'. This will open a dialog. 

![mobile-l3-content](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-content.png)

3g. Give a meaningful name for this experience (eg: 5OFF) so that it is easy to review. 

![mobile-l3-rename-experience](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-rename-experience.png)

3h. Click on 'Add Experience' and repeat steps 3f and 3g to add your 10FF and SHIPFREE experiences. After you complete this step, your screen should look like this

![mobile-l3-rename-experience](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-add-all-experiences.png)

3i. Click 'Next' and review your test setup. 

![mobile-l3-review-target-screen](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-review-target-screen.png)

3j. Click 'Next' to go to the Goal & Settings screen. On this screen, select 'Adobe Target' as your reporting source. 

Select Viewed an mbox > conversion > order-complete

![mobile-a1-review-target-reporting](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-a1-review-target-reporting.png)

In this lab exercise, we are using Target as a reporting source. You also have the option to use Analytics as a reporting source and choose one of your analytics metrics as your goal. While we won't be doing that in this lab, we will review the set up process and the results in Analytics in one of the subsequent exercises. 


3l. Click 'Save' and wait a few seconds for the activity to sync. Once it syncs, click on Activate

![mobile-l3-activate](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-activate.png)

### Step 4 : Verify your AB Test

4a. Go to Xcode and press the play button. 

4b. Target will now randomly assign you into one of the three test experiences. Tada! You've successfully created your first AB test. I got the 10OFF coupon. What did you get?

![mobile-l3-review-test](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-review-test.png)

