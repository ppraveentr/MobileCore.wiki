- Download the source ['MobileCore'](https://github.com/ppraveentr/MobileCore.git) to your subdirectory.
- Add below Projects to yours workspace.
```
MobileCore/
├── FTCoreUtility
├── FTMobileCore
└── FTMobileCoreUI
```
- Folow the steps provided in ['Embedding Frameworks In An App'](https://developer.apple.com/library/content/technotes/tn2435/_index.html) to link the 'MobileCore' frameworks to your Xcode project.
- Add the following imports to your bridging header.
	- #import <FTMobileCore/FTMobileCore.h>
	- #import <FTMobileCoreUI/FTMobileCoreUI.h>

That's it - now your are good to go and start writing beautiful application!  
Now let the MobileCode do most of the heavy lifting for you.
