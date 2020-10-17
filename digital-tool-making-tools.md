a simple list of tools to make apps/web-sites

### main
**Flutter**
  - Dart, which is basically Google’s version of Haxe
  - has hot-loading or whatever so you don’t have to build to see the UI, similar to a scene editor
  - just works
  - quick, light, simple
  - backed by Google, yet open-source?
  - follows both Android and iOS design guidelines 
  - this now seems to be by far the best choice for cross-platform native ui

Xamarin
  - C#
  - classic Mono build ‘n deploy can be slow, especially if using Visual Studio, and handling emulators ‘n crap, but, Mono is extremely well supported, so it’ll only get better
  - like .NET, it’s probably pays off for huge projects, since you get the features of C#

Cordova (by Apache, aka PhoneGap)
  - i don’t remember what, but something about it’s implementation seemed a but strange to me. May it wasn’t 100% native? Not sure...

React
  - i’m not a fan of javascript or anything web-related. I’d rather write it in a systems language and let the transpiler do it’s magic
  - i’m def not a fan of Facebook!

### others
HaxeUI
  - this is a super interesting option for game makers
  - HaxeUI allows native bindings through wxWidgets for desktop targets, but there are no mobile native UI bindings
  - using this for server-side code is awesome though, and node.js bindings are well maintained
  - can use NME and HaxeUI together to have the power of a core framework with native api bindings and the UI logic of HaxeUI. This combo allows for a lot of creative freedom. ...but NME’s user-base is tiny. :/
  - otherwise, can still use either Flixel/OpenFL/Lime, OpenFL/Lime, Heaps/HashLink, or Kha! Which is kinda amazing... Using Flixel to make apps?? Hahah. Why not!?

Kivy
  - python

- - -

http://www.haxeui.org/getting-started/backends/
  - so, HaxeUI only provides native UI for desktop targets via wxWidgets.
  - Heaps/HashLink, Flixel/OpenFL, NME, Kha all provide non-native UI for all targets (mobile, web, desktop)
  - * anyway, **this is pretty fucking amazing, especially when you’re already familiar with a backend because it’s the same backend for a game engine! You could just add particle effects to button presses or crazy screen transitions or whatever cool games stuff to your apps! This is wayyyy coooler. Forget the native crap!**
 - i’d guess NME is the best choice though, for native api bindings, in case you need to access something... say the camera, gps, windowing, or whatever