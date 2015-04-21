Welcome to the videoPlayer-ANE wiki! Please read the FAQ below and if your question is not found here, please ask it on the [issues](https://github.com/myflashlab/videoPlayer-ANE/issues) page

**Q** - do you have any plans for developing listeners? I really need my flash doc to know when the user has exited the player or when the video has ended.

**A** - you may use the following listeners.  

    NativeApplication.nativeApplication.addEventListener(Event.ACTIVATE, handleActivate);
    NativeApplication.nativeApplication.addEventListener(Event.DEACTIVATE, handleDeactivate);

***
**Q** - I am using this ANE to play youtube videos in my ios app. But I got a problem with some videos where the ANE crashes.

**A** - only public YouTube videos with no country or age restrictions can be accessed this way.
***
**Q** - I'm using this ANE with the zip an download manager at the same app. it seems there is conflict when using ANEs together in iOS

**A** - If you are using more than one ANE (Like video player and download manager) make sure to check Hide ANE-Library-Symbols option in the iOS package settings in Flash Builder 4.7 to avoid this error:

    duplicate symbol _OBJC_CLASS_$_Conversions

***
