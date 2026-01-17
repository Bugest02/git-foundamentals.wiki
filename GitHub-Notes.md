# GitHub repository settings
* Pull Request settings (determining the users and actions that must be taken to approve a Pull Request, preventing any error when merging)
* Wiki (Only for public repositories or paid users to use in private repositories). Helpful to add pages like this one and add extra documentation or notes. 
* Issues Templates for nicely structured issues.  

# GitHub Recommended branch format
* master: Always reflects production-ready code.
* develop: Contains the latest development work for the next release.
* feature/*: Used to create new features; branched from develop and merged back when complete.
* release/*: Prepares a new production release from develop; allows final testing and minor bug fixes.
* hotfix/*: Used to quickly patch production issues; branched from master.