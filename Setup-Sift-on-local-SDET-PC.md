
# #1. Environment

1. Local PC of SDET (Mac)
1. XCode
1. iOS/macOS simulators and devices

# #2. Youtube Config Instructions

https://www.youtube.com/playlist?list=PL0NKQzzeSJhbNOKjvs_8acstqI_qGGSV4 

# #3. Pre-requirements


## #3.1. Setup SDK

### Install SDK
1. Install Xcode from the App Store on your Mac.
2. We support Xcode 13 and Up (App Store -> Xcode)
https://developer.apple.com/documentation/xcode 
3. Install Command Line Tools for Xcode.

### External requirements:

For running Sift you have to install Homebrew.
First check if you have it on your Mac. Open terminal and write the command:

`brew -v`

If the terminal shows you the Homebrew version you can continue with the next step. If not, just follow the instructions from the official Homebrew documentation.
https://docs.brew.sh/Installation

## #3.2. Setup applications builds

### Application which is tested and autotests 

1. Open your application from Xcode and create a Test Plan. Then make build for testing: Product -> Build For -> Testing 

2. Go to DerivedData folder and find the path to the file .xctestrun. This path will be used in the config.json file in next steps as a value for key "xctestrunPath".

### Build binary for XCUITest from terminal

You can use the terminal to build for testing. In this case, you can specify a path to DerivedData. It will be easier to find the xctestrun file. And then you can get the path to the xctestrun file from this directory and in the next steps as a value for key "xctestrunPath".

Example:

`xcodebuild -workspace MyApp.xcworkspace -scheme MyAppScheme -sdk iphonesimulator -destination 'platform=iOS Simulator,name=iPhone 12,OS=16.2' -derivedDataPath pathToFolderForXctestrunFIle build-for-testing`

## #3.3. Setup sift node(s)

### Sift node(s), how to build and setup 
1. Go to https://github.com/engeniousio/sift-ios (production branch)
2. Create a new empty folder on your computer and clone SIFT repo. 
3. Open terminal, go to the folder with SIFT, and write this command 

`sh make.sh ` 

4. When the script is successfully completed, write the next command 

`swift build -c release `

And wait till the build will be completed. 

5. Enable remote login:

System Preferences -> Sharing -> Remote Login

6. Set up SSH key

7. Create a config.json file.

Example:
```
{
 "xctestrunPath": "path to .xctestrun, this file generate by Xcode when make a build for test",
    "outputDirectoryPath": "path where tests results will be collected",
    "rerunFailedTest": 1, //attempts for retry
    "testsBucket": 1,
    "testsExecutionTimeout": 120, //timeout
    "nodes": //array of nodes (mac)
    [
        {
          "name": "Node1",
          "host": "127.0.0.1",
          "port": 22,
          "deploymentPath": "path where all necessary stuff will be stored on the node",
         "UDID": {
                        "devices": ["devices udid, can be null"],
                        "simulators": ["simulators udid, can be null"]
                    },
          "xcodePath": "/Applications/Xcode.app",
          "authorization": {
            "data": {
              "username": "username",
              "password": "password"
            }
          }
        }
    ]
}
```

### Description of fields in the table
|Field|Description|
|:----|:-----|
|xctestrunPath|to get this file you have to build the project for tests and then go to DerivedData folder and find the path to the file .xctestrun|
|outputDirectoryPath|in your SIFT folder create Results folder and give the path to this key|
|host|127.0.0.1, - Localhost has always the IP address 127.0.0.1. For remote nodes use the ip address of the remote machine|
|port|22 - for SSH connection|
|username|name of your machine - use the terminal command “echo $USER” and you will see the name of your machine|
|password|password of your machine|
|deploymentPath|you can create WorkspaceSift folder right in your SIFT folder. Sift creates copies of test runners on every node and keeps and uses them from this folder|

### How to set up SSH key

1. The first step is to create the key pair on the client machine:

`ssh-keygen -t rsa`

2. Once you have entered the Gen Key command, you will get a few more questions about file in which to save the key and a passphrase but use default id_rsa name for key and empty passphrase.
3. Once the key pair is generated, it’s time to place the public key on the server that we want to use. You can copy the public key into the new machine’s authorized_keys file with the command:

`cp ~/.ssh/id_rsa.pub ~/.ssh/authorized_keys`

4. Alternatively, you can add in the keys using SSH (if authorized keys exists):

`cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys`

5. Make sure that remote login is allowed on your machine:

`ssh username@ip-address`

6. Now you can go ahead and log into your user profile and you will not be prompted for a password. However, if you set a passphrase when creating your SSH key, you will be asked to enter the passphrase at that time (and whenever else you log in in the future).

### How to create Xcode scheme for running Sift from SDK

1. In Xcode create a new scheme for running Sift. 
2. Choose “Run” in the left panel. 
3. Add Arguments Passed On Launch:

“run” command for running tests

“--config” + the path to config.json file on your sift node

“--verbose”

Using this scheme you can run Sift from Xcode.


## #3.4. Setup test nodes

### Local simulators and connected devices 
You have to check simulators UDID for every node separately because they are different for different machines.
You can do it by the same way as was mentioned before:
1. Go to Xcode -> Window->Devices and Simulators
2. In this window you can observe the data about connected devices or simulators, and the field “Identifier is” your UDID.


### How to set up multiple simulators of the same model
Xcode gives you one simulator for one model by default. But if you need to run your tests with the same model you can add it manually.
1. Open Xcode -> Window -> Devices and Simulators
2. Tap Add button(“+”) in the bottom left corner
3. In the “Create a new simulator” choose the needed model, give a different name and choose the OS version.


### Special cases for device setup 
Running on a device you may face several issues. 
There are some recommendations to check before running on a device: 
1. check that you have trusted certificates (Xcode -> Preferences -> Accounts -> Manage certificates), 
2. check that your app is verified on the device (Settings -> General -> VPN & Device Management), 
3. make a special device build for testing (choose your device or Any iOS Device(arm64) in Xcode before building for testing)


# #4. Workflow


## #4.1. Environment readiness

Please check that all Pre-requirements (#3) are met


## #4.2. Run of tests

Run of tests, how to run (all setup actions were done before) 

When you are ready with your own config.json file, go to the SIFT repo-> .build -> release and save config.json file here. 

The .build folder is supposed to be hidden. To make your folders unhidden just follow next commands: use shortcut “command+shift+>”  (or in terminal type in `defaults write com.apple.Finder AppleShowAllFiles true` and press “Enter” 
Then type in `killall Finder` and press “Enter” again) and you will see hidden files, you need to open the “.build->release” folder and paste here your JSON file.

### How to start test run from SDK IDE 

In Xcode choose the scheme you’ve created for running Sift and run the project. 

### How to start test run from command line
In terminal go to sift -> .build -> release folder (the folder where Sift executable is located) and write commands:

`./sift run --config config.json` // run tests

`./sift list --config config.json` // print all tests from the bundle (check before run)

## #4.3. Test results

Test results, how to view (all runs were done before) 

### How to view results from Finder
When you have your tests run, go to the directory that you set in config.json file as a value for "outputDirectoryPath" and check the output.

### How to view results in different formats
Go to "outputDirectoryPath" that you set in config.json file and check results in formats .json, .txt, .xcresult and .xml.

### How to view results from command line
You can view results in the command line only if you run tests from the command line. The instructions of running tests from command line is in #4.2.2.2.

### How to view results from Xcode
Xcode -> sift -> Results/final

### Special case
If you want to keep all run results you have to move them in a separate folder, because Sift refreshes the Results folder before every new test run.











