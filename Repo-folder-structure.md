This is the planned folder structure for this repo

root
* docs - Any general docs for the repo, other than the README.md in the root
    * images
* keyword-models - Example keyword .table files & document
* clients
    * cpp-console
    * csharp-dotnet-core
        * voice-assistant-test
    * csharp-wpf
    * java-android
    * csharp-uwp
    * configs - Example configuration file & document
* custom-commands
    * scripts (scripts common to all apps)
    * hospitality
        * deployment (Azure deployment and provisioning scripts)
        * skill (hold a single file -- the custom command .json file)
        * visualization (HTML, png)
        * azure-function
        * test
            * wav
    * <another skill>
* bots
    