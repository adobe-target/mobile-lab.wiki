### Step 1: What are mbox parameters and when to use them
Target becomes more powerful when you send custom data about your users. As a real time decisioning engine, you can optimize and personalize the content based on real time behavior inside your app. Here are some common examples

- A banking app that wants to show credit card offers if the user goes to a particular screen
- A retail app that wants to tell their users about free shipping if the cart total is above $100

Some of these data points are temporal and might be applicable only during the current visit or the session. You can send these custom data points in your Target call as **Mbox parameters**

### Step 2: Add some mbox parameters to the target call. 

2a. Go to `MboxParamsViewController.m`

2b. On line #38, replace the a1 in the target location with your unique user number. eg: If you number is k1, change it to k1-mobile-mboxparams. 

2c. mboxParamaters should be passed as a dictionary to the Target call. On line #33 and #34, there are two key-value pairs (@"business", @"currentCategory", @"yes", @"isloggedin") in the dictionary named targetParams. This dictionary is passed along with the target call. 

2d. This step is just to verify and understand how the mbox parameters are attached to the Target call. Build the app and open the open the debug console(**⇧ ⌘ Y** (Shift + Command + Y)) if it is not already open. In your app, go to Customdata > mbox parameters. In the debug console you will see a call to Target like this

 




We will use these two mbox params to build our audience. 



