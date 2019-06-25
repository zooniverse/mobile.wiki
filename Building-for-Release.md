## Automated
Our build scripts are powered by [Fastlane](https://fastlane.tools/). 99% of the time you should use the automated scripts to build and push the Android and iOS apps to Google Beta and Testflight because they will automatically clean the projects and node modules and handle incrementing the build numbers.

That being said, there are few things you will need to do in order to get your dev environment ready to use the build scripts.

### General Preperation:

- Make sure Ruby is installed on your machine  
- Install Fastlane using either  
RubyGems: `sudo gem install fastlane -NV`  
Hombrew: `brew cask install fastlane`

***Note:*** You will probably be asked to add `export PATH=“$HOME/.fastlane/bin:$PATH”` to your bash profile

***Another Note:*** You may need to run the following line if you are having issues connecting to the private repo for `match`:  
`ssh-add -K ~/.ssh/id_rsa`  
This will add you github ssh private key to ssh-agent.



### iOS Preperations:
   Before getting everything setup it is probably worth spending some time understanding how [Fastlane match](https://codesigning.guide/) works.

- Make sure that you have access to the [private repo](https://github.com/zooniverse/mobile-provisioning-profiles) that houses our provisioning profiles.
- Make sure that you have access to the zooniverse Passbolt password manager
- Download the development and distribution certs from the [Apple Developer Portal](https://developer.apple.com/account/ios/certificate/?teamId=888MXXMABP) to your keychain.

- Follow the instructions in [this readme on our provisioning profiles](https://github.com/zooniverse/mobile-provisioning-profiles).

Now you should be able to run the build script in the main directory.   
	`./buildiOS.sh patch`

One thing to note here is you can either put either 'major', 'minor' or 'patch' in as parameter depending on the type of version update you want to do.

If this is your first time building for iOS using fastlane you will be prompted for a password to decrypt the provisioning profiles stored in git. You can find the password in Passbolt under 'fastlane'.  

  If everything runs correctly, you will be prompted to enter in a new version number and then the script will build and push your build to Testflight, where you can eventually promote that build manually for release.

#### Android Preperations:

To start, you need to download a service account JSON. This gives your machine rights to upload Android builds to the Google Play console.

- Navigate [Service accounts](https://console.developers.google.com/iam-admin/serviceaccounts/project?project=643622617518) under the google developer portal. Make sure you are logged in android@zooniverse.org.
- From the list of Service accounts select the actions menu for the account named 'fastlane' from there select 'Create Key' and download it as a JSON
- Save the json key anywhere on your machine (make sure it is not saved to version control)
- Update your `.bash_profile` to contain export `export SERVICE_ACCOUNT_JSON={LOCATION OF SERVICE JSON}`

Now you should be able to run the build script from the main directory.  
`./buildAndroid.sh patch`

One thing to note here is you can must put either 'major', 'minor' or 'patch' in as parameter depending on the type of version update you want to do.

If everything runs correctly, you will be prompted to enter in a new version number and then the script will build and push your build to PlayStore Beta, where you can eventually promote that build manually for release.

### Building both

Once both builds are building successfully, you should be able to run:

`./buildAndroidAndIOS.sh`  

One thing to note here is you can either put 'major', 'minor' or 'patch' in as parameter depending on the type of version update you want to do. The script will default to 'patch'

This will basically do a clean build and open up the iOS and Android  fastlane scripts in two new windows. Don't forget to answer the prompts the on both of the scripts.


## Manual

Manual instructions for [Android](https://docs.google.com/document/d/14yNuwpYofV2m5hYle3zg19fJKUk3ymYU2RkkN75DlF8/) and [iOS](https://docs.google.com/document/d/1kMbryj3tvJhnXkdIgHcnmOJQqwh_VMLspuCFYJfn_0s/edit) can be found in our google drive.