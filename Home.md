Welcome to the whisktool wiki!

(just some initial thoughts)
- Initial things to investigate

  - Whisk CLI is based on cobra: https://github.com/spf13/cobra

  - yaml (go) package for processing YAML files

  - re-usability of OpenWhisk go CLI libraries
     - the i8n stuff in the Go CLI should be re-used

  - establish structure for code to run as CLI


##Potential wsktool commands:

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
wsktool remove -p /User/myProject -/manifestPath -d /deploymentFilePath

###Generate an empty template
wsktool init -n projectName -p /User/projectDir  (we'll need more flags here to set namespace, etc)

## Defaults

### Proposal:
- The tool should be installed alongside the CLI, so we can look in ~/.wskprops for user credentials, default namespace, apiHost.
- A minimal project is a directory that contains a single source code file, e.g. helloWorld.swift and (?) manifest/deployment combination
  - As default: filename w/o extension is name of action
  - A subdirectory is used to declare a package.  Contents of the subdirectory are automatically part of the package
