#Welcome to the WhiskTool Wiki!

An OpenWhisk project/service/application consists of:

* a collection of files containing source code for serverless actions
* a manifest file that declares OpenWhisk entities (actions, triggers, rules) and their relationships, metadata about the service, dependencies on other github related projects, triggers that are tied to event feeds
   * proposed names: `manifest.yml`, `serverless.yml`
* a deployment file that declares parameter bindings and other specific deployment values
   * propose name: `deployment.yml`
There is a potential set of defaults that can be make some items above optional (see below)

##Proposed `wsktool` commands:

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

###Generate an empty template
`wsktool init -n projectName -p /User/projectDir`  (we'll need more flags here to set namespace, etc)

## Defaults

### Proposal:
- The tool should be installed alongside the CLI, so we can look in ~/.wskprops for user credentials, default namespace, apiHost.
- A minimal project is a directory that contains a single source code file, e.g. helloWorld.swift and (?) manifest/deployment combination
  - As default: filename w/o extension is name of action
  - A subdirectory is used to declare a package.  Contents of the subdirectory are automatically part of the package