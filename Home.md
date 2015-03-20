## Rationale
Jenkins has various ways to configure jobs execution order , such as built-in trigger **Build after other projects are built**, post-build action **Build other projects** and plenty of plugins. However, if you want to leverage Jenkins not only as a CI tool, but a sophisticated deployment platform, you will still miss the fine-grained build steps control seen in other tool such as BuildForge. 

## Meet Coordinator
Coordinator plugin brings a whole new project type _Coordinator Project_, together with a specified Builder, to allow include other Jenkins jobs as _atomic_ steps, define orders an dependencies accordingly simply by drag-and- drop.