# Plan for Development

## The principles of development
1. We use agile practices. An iteration lasts for 2 weeks. 
1. We use test driven practise. Unit tests should be created before coding.

## Plan
### Iteration 1 ( Oct.31 ~ Nov.11 )
* Set up code structure, enable build/test and enable travis CI. ([Issue #16](https://github.com/openwhisk/wsktool/issues/16)David)
* Parse manifest.yaml. ([Issue #18](https://github.com/openwhisk/wsktool/issues/18) Daisy)
* Handle .wskprops ( Paul )
* Create an apiClient that integrates with the go-whisk package ([Issue #4](https://github.com/openwhisk/wsktool/issues/4) Paul)
* Implement func to update/delete packages by invoking OpenWhisk APIs
* Implement func to update/delete actions by invoking OpenWhisk APIs
* Implement "wsktool deploy" to deploy testcase1
* Implement func to update/delete triggers by inovking OW APIs
* Implement func to update/delete rules by invoking OW APIs

### Iteration 2 ( Nov.14 ~ Nov.25 )
* Parse deployment.yml.
* Implement "wsktool deploy" to deloy testcase2
* Implement func to update/delete feeds by inovking OW APIs
* Implement "wsktool deploy" to deloy testcase3
* Documents

### Iteration 3 ( Nov.28 ~ Dec.9 )
* Implement "wsktool init"
* Implement "wsktool delete" to delete testcase1
* Implement "wsktool delete" to delete testcase2
* Implement "wsktool delete" to delete testcase3

### Backlogs
* Set up build/test code structure and enable travis CI.
* Set up command line structure.(Done)
* Parse deployment.yml and manifest.yaml.
* Define three test cases. ([Issue #12](https://github.com/openwhisk/wsktool/issues/12) Daisy)
* Implement func to update/delete packages by invoking OpenWhisk APIs
* Implement func to update/delete actions by invoking OpenWhisk APIs
* Implement "wsktool deploy" to deploy testcase1
* Implement func to update/delete triggers by inovking OW APIs
* Implement func to update/delete rules by invoking OW APIs
* Implement "wsktool deploy" to deloy testcase2
* Implement func to update/delete feeds by inovking OW APIs
* Implement "wsktool deploy" to deloy testcase3
* Implement "wsktool init"
* Implement "wsktool delete" to delete testcase1
* Implement "wsktool delete" to delete testcase2
* Documentation

## Epic
#### 1. An end user can deploy a package with a command line
+ 1.1 The user deploys an action with a command line
+ 1.2 The user deploys a trigger with a command line
+ 1.3 The user deploys a rule with a command line

#### 2. An end user can delete a package with a command line

#### 3. An end user can update a package with a command line

#### 4. An end user can initiate a package folder with a command line