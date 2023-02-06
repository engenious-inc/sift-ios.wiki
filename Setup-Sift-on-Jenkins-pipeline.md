
# #1. Environment

1. Jenkins environment
1. AWS EC2 nodes
1. iOS, XCode
1. iOS/macOS simulators and devices


# #2. Links

YouTube TODO add link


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


SCM is scheduler with parameters used for scan git repository changes.


### #3.1.5. Common scheme of pipeline


## #3.2. Applications builds in pipeline


## #3.3. Sift nodes in pipeline


## #3.4. Test nodes and runs in pipeline


## #3.5. Deployment in pipeline


## #3.6. Report artifacts in pipeline


# #4. Workflow


## #4.1. Environment readiness

Please check that all Pre-requirements (#3) are done


## #4.2. Run of tests


## #4.3. Test results













