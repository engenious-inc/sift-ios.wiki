
# #1. Environment

1. Jenkins environment
1. AWS EC2 nodes
1. iOS, XCode
1. iOS/macOS simulators and devices


# #2. Youtube Config Instructions

https://www.youtube.com/playlist?list=PL0NKQzzeSJhaIao-fNRDA7WvKlvvDL_Ck


# #3. Pre-requirements

## #3.1. CI/CD pipeline setup

### #3.1.1. Data storage


1. All github repositories with
* Application(s)
* Sift
2. Create separate github user for Jenkins if needed for each repository
* Github guide https://docs.github.com/en/get-started/signing-up-for-github/signing-up-for-a-new-github-account
* Git repository and Jenkins job guide https://www.thegeekstuff.com/2016/10/jenkins-git-setup/ 


### #3.1.2. Links for documentation

1. create AWS ec2 instance with Jenkins:[ https://devopsarticle.com/how-to-install-jenkins-on-aws-ec2-ubuntu-20-04/](https://devopsarticle.com/how-to-install-jenkins-on-aws-ec2-ubuntu-20-04/)
2. install «git» plugin for manipulations with git in pipeline: https://plugins.jenkins.io/git/ 
3. Install credentials binding plugin: https://plugins.jenkins.io/credentials-binding/
4. create setup macos jenkins node: https://www.macstadium.com/blog/setting-up-a-macstadium-hosted-mac-mini-as-a-jenkins-build-agent 
5. create empty Jenkins pipeline guide:[ https://www.jenkins.io/doc/book/pipeline/getting-started/](https://www.jenkins.io/doc/book/pipeline/getting-started/)
6. go to pipeline settings

### #3.1.3. General CI/CD setup

-general section setup

-parameterized build is optional parameter, in current pipeline it is used for changing git branch

<img width="525" alt="Screenshot 2023-02-06 at 14 49 23" src="https://user-images.githubusercontent.com/108512552/216979504-210044f5-5ca4-4fde-befa-71d243c5f5be.png">





### #3.1.4. Triggers

Build triggers setup:

<img width="584" alt="Screenshot 2023-02-06 at 16 11 56" src="https://user-images.githubusercontent.com/108512552/216980182-d05d7c26-93c9-416b-b97d-979271f4fcd8.png">

SCM is scheduler with parameters which is used for scan git repository changes.


### #3.1.5. Common scheme of pipeline

Pipeline build has to be made in macos agent: 
https://www.macstadium.com/blog/setting-up-a-macstadium-hosted-mac-mini-as-a-jenkins-build-agent

Pipeline has 5 stages: 


1. Checkout: get data from app and sift repositories. 
2. Build App: build app ipa and test app. 
3. Build Sift: build sift utility. 
4. Test: run tests with iOS simulators.
5. Post Actions: add test report and ipa file to Jenkins for successful build case. 

<img width="633" alt="Screenshot 2023-02-06 at 16 17 55" src="https://user-images.githubusercontent.com/108512552/216981383-5d0299c2-31c4-4cfd-a8a6-b9db43c5ab7d.png">



## #3.2. Applications builds in pipeline

### Checkout
Get app repository and sift repository source code:
Credentials guide: https://www.jenkins.io/doc/book/using/using-credentials/

```
   stage('Checkout') {
      steps { 
        checkout([
            $class: 'GitSCM', 
            branches: [
                [name: 'origin/module7/testplan']
            ], 
            doGenerateSubmoduleConfigurations: false, extensions: [], 
            submoduleCfg: [], 
            userRemoteConfigs: 
            [
                [credentialsId: 'f6dbea2c-d1e0-42a7-80de-227db9a69f23', url: 'https://github.com/engeniousio/hsu-ios-orderme.git']
            ]
        ])
        checkout([
            $class: 'GitSCM', 
            branches: [
                [name: 'origin/production']
            ], 
            doGenerateSubmoduleConfigurations: false, extensions: [], 
            submoduleCfg: [], 
            extensions: [[$class: 'RelativeTargetDirectory', relativeTargetDir: 'sift-ios']],
            userRemoteConfigs: 
            [
                [credentialsId: 'f6dbea2c-d1e0-42a7-80de-227db9a69f23', url: 'https://github.com/engeniousio/sift-ios.git']
            ]
        ])
      }
    }
```

### Build App

Build app ipa file and test app. They are signed with app key.
Credentials guide: https://www.jenkins.io/doc/book/using/using-credentials/

```
 stage('Build App') {
        steps {
            timeout(time: 30, unit: 'MINUTES') {
                  script {
                        sh '''
                        xcodebuild clean PROVISIONING_PROFILE=xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx -scheme orderMeStubTest -workspace orderMe.xcworkspace  -archivePath Output/hsu-ios-orderme.xcarchive archive
                        xcodebuild -exportArchive -archivePath Output/hsu-ios-orderme.xcarchive -exportPath IpaFile -exportOptionsPlist orderMe/export.plist
                        xcodebuild -workspace orderMe.xcworkspace -scheme orderMeStubTest -sdk iphonesimulator -destination 'platform=iOS Simulator,name=iPhone 14,OS=16.2' -derivedDataPath build build-for-testing
                    '''
                    }
            }
        }
    }
```



## #3.3. Sift nodes in pipeline

Build sift in separate folder:

```
  stage('Build Sift') {
      steps {
        timeout(time: 30, unit: 'MINUTES') {
            script {
                sh '''
                    cd sift-ios
                    swift build -c release
                '''
            }
        }
      }
    }
```



## #3.4. Test nodes and runs in pipeline

### Setup pipeline

Get simulator UDID in Xcode to boot it if device visualization is needed. You can get UDIDs in "Window" -> "Devices and Simulators" Xcode option in identifier field:

<img width="623" alt="Screenshot 2023-02-06 at 17 46 46" src="https://user-images.githubusercontent.com/108512552/217002802-6802917e-64ab-4530-9749-19c6a28c02ad.png">

### Add path to your sift config.json in sift run command  “–config” parameter.

```
 stage('Test') {
      steps {
        timeout(time: 120, unit: 'MINUTES') {
            script {
                sh '''
                    xcrun simctl shutdown all
                    xcrun simctl erase all
                    open /Applications/Xcode.app/Contents/Developer/Applications/Simulator.app
                    xcrun simctl boot F6BF626A-BE16-44DC-9B61-C5C1F6EA725B
                    xcrun simctl boot B90E33A2-8129-4374-805D-31CA33107E60
                    xcrun simctl boot C5F28C43-6FA1-43C4-B2F5-030C22A7C9CC
                    xcrun simctl boot 28A5BE6D-CB3D-4B42-B3F4-B06F2D665AFE
                    
                    
                    ./sift-ios/.build/release/sift run --config path/to//config.json
                 '''
            }
        }
      }
    }
}
```

### Knowing issues:
    “xcrun simctl shutdown all” command doesn`t work for unknown reasons. If this issue appears, the command “xcrun simctl shutdown” need to be run for every device id.




## #3.5. Deployment in pipeline

Ipa file will be saved in a separate file with sift test reports if run was successful. 

```
success {
            dir('') {
                archiveArtifacts artifacts: 'IpaFile/, sift-ios/SiftResults/final/final_result.xcresult/,sift-ios/SiftResults/final/final_result.json,sift-ios/SiftResults/final/final_result.txt,sift-ios/SiftResults/final/final_result.xml'
            }
            notifyBuild('SUCCESSFUL')
        }
```


## #3.6. Report artifacts in pipeline

Save tests run report in Jenkins as artifact.

Jenkins artifact guide: https://www.jenkins.io/doc/pipeline/tour/tests-and-artifacts/

```
  post {
        // only triggered when blue or green sign
        success {
            dir('') {
                archiveArtifacts artifacts: 'IpaFile/, sift-ios/SiftResults/final/final_result.xcresult/,sift-ios/SiftResults/final/final_result.json,sift-ios/SiftResults/final/final_result.txt,sift-ios/SiftResults/final/final_result.xml'
            }
            notifyBuild('SUCCESSFUL')
        }
        // triggered when red sign
        failure {
            dir('') {
                archiveArtifacts artifacts: 'sift-ios/SiftResults/final/final_result.xcresult/,sift-ios/SiftResults/final/final_result.json,sift-ios/SiftResults/final/final_result.txt,sift-ios/SiftResults/final/final_result.xml'
            }
            notifyBuild('FAILURE')
        }
    }
}
```

# #4. Workflow


## #4.1. Environment readiness

Please check that all Pre-requirements (#3) are done


## #4.2. Run of tests

### Run options: 
* Build will be triggered by schedule after new changes in repository
* You can start build manually with “build now” option

<img width="621" alt="Screenshot 2023-02-06 at 18 04 18" src="https://user-images.githubusercontent.com/108512552/217007106-59ab65c5-b014-4de1-abfc-7db36f85bae6.png">

### Running process:

<img width="612" alt="Screenshot 2023-02-06 at 18 05 01" src="https://user-images.githubusercontent.com/108512552/217007268-6821f2b6-4ef7-40a3-880d-96c59203c1bc.png">




## #4.3. Test results


To get test results you need to click on finished or failed build and go to build Artifacts link:

Builds list:

<img width="624" alt="Screenshot 2023-02-06 at 18 05 58" src="https://user-images.githubusercontent.com/108512552/217007494-7a8582a5-27be-426e-a825-bea13fbe0eac.png">

Artifacts link:

<img width="664" alt="Screenshot 2023-02-06 at 18 06 40" src="https://user-images.githubusercontent.com/108512552/217007675-17c0a753-bdd4-412a-a74e-95bab4836621.png">


Open report in the browser or upload zip archive with all files and open them locally.




