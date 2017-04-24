#Welcome to the WhiskTool Wiki!

An OpenWhisk project/service/application consists of:

* a collection of files containing source code for serverless actions
* a manifest file that declares OpenWhisk entities (actions, triggers, rules) and their relationships, metadata about the service, dependencies on other github related projects, triggers that are tied to event feeds
   * proposed names: `manifest.yml`, `serverless.yml`
* a deployment file that declares parameter bindings and other specific deployment values
   * propose name: `deployment.yml`
There is a potential set of defaults that can be make some items above optional (see below)

##Proposed `wsktool` commands:

modes: 
     * interactive vs non-interactive (prompt user for missing values, confirmation of actions)

###Deploy a service
`wsktool deploy -p /User/myProject -m /manifestPath -d /deploymentFilePath`
* -p Optional path to project.  Default: current directory
* -m Optional path to manifest file.  Default: look in current directory
* -d Optional path to deployment file. Default: look in current directory

Not sure we need this, but we could also have the ability to pick and choose pieces of the deployment. So something like:

`wsktool deploy -a actionName -m /manifestPath -d /deploymentFilePath`
This deploys an action.

`wsktool deploy --package pacakgeName -m /manifestPath -d /deploymentFilePath`
This deploys everything in a package

###Remove a service
`wsktool remove -p /User/myProject -/manifestPath -d /deploymentFilePath`

There should be a prompt to confirm removal

###Generate an empty template
`wsktool init -n projectName -p /User/projectDir`  (we'll need more flags here to set namespace, etc)

## Defaults

The wsktool can use some conventions to install code on behalf of the developer.  This "default" mode can be switched on and off.  

`wsktool --no-default yes`

When off, the tool operates only on what it reads from the manifest and deployment files.  When on, some conventions can be used which may reduce the items in the manifest file.  The main example of this is for packages and actions.  For example, imagine the following directory structure

```
- whiskproject
   |_ action1.js                      // JS action in default package
   |_ action_source_code.swift        // Swift action in default package
   |_ mypackage1                      // package 
          |_action2.js                // action installed as mypackage1/action2
   |_ mypackage2
          |_action3.swift             // action installed as mypackage2/action3
          
```

* Actions will be installed for each source code file using the filename as the action name.  The file extension indicate the desired runtime.
* Directories underneath src indicate packages.  The package name is the directory name
* Source code inside package directories are installed as members of the package

### Proposal:
- The tool should be installed alongside the CLI, so we can look in ~/.wskprops for user credentials, default namespace, apiHost.
- A minimal project is a directory that contains a single source code file, e.g. helloWorld.swift and (?) manifest/deployment combination
  - As default: filename w/o extension is name of action
  - A subdirectory is used to declare a package.  Contents of the subdirectory are automatically part of the package

### Contributing
* [Git-guidelines](https://github.com/openwhisk/openwhisk-wskdeploy/wiki/Contributing:-Git-guidelines)