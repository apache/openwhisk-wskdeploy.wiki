Welcome to the whisktool wiki!

(just some initial thoughts)
- Initial things to investigate

  - Whisk CLI is based on cobra: https://github.com/spf13/cobra

  - yaml (go) package for processing YAML files

  - re-usability of OpenWhisk go CLI libraries
     - the i8n stuff in the Go CLI should be re-used

  - establish structure for code to run as CLI


Potential wsktool commands:

Deploy and remove
wsktool deploy -p /User/myProject -m /manifestPath -d /deploymentFilePath
wsktool deploy -f functionName -m /manifestPath -d /deploymentFilePath (?)

Remove a project
wsktool remove -p /User/myProject -/manifestPath -d /deploymentFilePath

