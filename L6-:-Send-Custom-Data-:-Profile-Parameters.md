### Step 1: What are profile parameters 

Profile parameters are stored in the visitor profile store and are persistent across sessions and channels. Profile parameters 

- Are accessible across multiple mboxes and activities (eg: total spend in a given month)
- Are useful for storing cross channel profile data that is synced in real time (eg: a search term on the website that you can use to modify your app experience)
- Can be queried using a REST API
- Can be updated individually or in bulk. 

### Step 2: Setting profile parameters

Any key that has a prefix profile followed by a period/dot (eg: profile.totalSpend, profile.lastSearchTerm, profile.zipcode)

In ProfileParamsViewController.h, we are setting profile parameters and we will use that to show different experiences. 

If you are a Game of Thrones fan, set the last name of popular characters from the show on profile.lastname and use the images from the GOT folder to see the banners on the screen. 

If you are a NBA fan, set the last name of top players this season, you will see the team logos on the screen. 

### Step 3 : Set up an XT test. 

3a. Create your audience. All the values should be under 'Visitor Profile'

3b. Choose and image offer and select the right images. 





