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

After you delete line #29 and #53, your method should look like this

![mobile-l5-uncommen-method](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l5-uncomment-method.png)


1c. Here `a1-mobile-xt` is the name of the target location. Replace a1 with your unique user number. Use the same user number you used for the AB activity. 

![mobile-l5-replace-user-number](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l5-replace-user-number.png)

