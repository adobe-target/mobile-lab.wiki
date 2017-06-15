It is important to verify that all your experiences look right on all the devices that you care about. In order to do that you will have to force the device/user-id that you have to the experience that you want to see. There are multiple ways to accomplish. 

## 1. Using QA Parameters and QA Audiences
Use this method if you have access to a dev build of the app and if you can ability to add the QA param. 

#### 1a.Set a QA param in your Target request

```
NSDictionary *targetParams = [[NSDictionary alloc] initWithObjectsAndKeys:
                                  @"ios.qa", @"envVariable", // set this dynamically based on your 
                                                            // environment eg:android.staging, ios.prod etc
                                  nil];
    
ADBTargetLocationRequest* locationRequest = [ADBMobile targetCreateRequestWithName:@"your-mbox-name"
                                                                     defaultContent:@"Hello there!"
                                                                          `parameters:targetParams];
```

#### 1b.Create a QA audience in the Target UI

Using the envVariable that was set in the Target request from the app, create an audience

<< Insert Image>>

### 1c. Add this audience to your QA Experience Targeting Activity

Create a seperate QA Experience Targeting (XT) activity with the audience that you created in the previous.

Now this activity will be restricted to one those devices/users who have this parameter. Add the experiences one by one in the UI and see if it is displaying as you would expect. 

<< Insert XT Image>>


## 2. Using Profile Parameters and Profile Update API
Use this method if you have access only to the app on a device. If you have to set up automation scripts for QA, this is an appropriate way to do it. 

You need to know the tntId/mboxPC or the thirdPartyId of the device where you want to QA. 

#### 2a. Find your tntId or thirdPartyId. 

The tntid is automatically set by the SDK. The thirdPartyId will generally be a login id or uuid. If you have a proxy look for 'tntid' or 'thirdPartyId' in the body of the Target request. 

#### 2b. Look up your Target profile. 

Target provides a profile API with which you can find the profile for a given tntid or thirdpartyID

Here is an example
`http://adobetargetmobile.tt.omtrdc.net/rest/v1/profiles/thirdPartyId/your-crm-id-or-uuid?client=adobetargetmobile`

In the example, replace 'adobetargetomobile' and 'your-crm-id-or-uuid' with your Target client code and your thirdPartyId.

#### 2c. Add a QA Experience Profile Parameter

Using the profile update API, add a profile parameter to indicate the QA Experience that you want to enroll in. 
Here is an example, that sets the profile parameter `qaExperience` to 'A'

`http://adobetargetmobile.tt.omtrdc.net/m2/adobetargetmobile/profile/update?mbox3rdPartyId=your-crm-id-or-uuid&profile.qaExperience=A`

Like in the previous example, update the clientcode and the thirdPartyId. If you want to enroll this device in the 'B' experience, change the `profile.qaExperience` in the  URL to B. 

Go to the URL in the previous step to see if the profile parameter got updated. 

#### 2d. Create your QA Audiences

Using the profile parameter that you just set, create an audience. It might take a few mins for this to show up in the 'Visitor Profile' dropdown.

<< Insert Image>>

#### 2e. Create your QA Experience Targeting Activity

Create an Experience Targeting activity using the audiences that you just created. Make sure you use the same experience/offers that you have in your production activity. 

<< Insert Image>>


  


