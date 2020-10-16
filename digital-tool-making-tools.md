a simple list of tools to make apps/web-sites

Haxe
  - not sure how HaxeUI with wxWidgets works, but it should provide native api...?
  - using this for server-side code is awesome though, and node.js bindings work well

Flutter
  - uses Dart, which is basically Google’s version of Haxe
  - has hot-loading or whatever so you don’t have to build to see the UI, similar to a scene editor

Xamarin
  - C#, classic .NET style build ‘n deploy

React
  - i’m not a fan of javascript or anything web-related. I’d rather write it in a systems language and let the transpiler do it’s magic
- - -

http://www.haxeui.org/getting-started/backends/
  - so, HaxeUI only provides native UI for desktop targets via wxWidgets.
  - Heaps/HashLink, Flixel/OpenFL, NME, Kha all provide non-native UI for all targets (mobile, web, desktop)
  - * anyway, **this is pretty fucking amazing, especially when you’re already familiar with a backend because it’s the same backend for a game engine! You could just add particle effects to button presses or crazy screen transitions or whatever cool games stuff to your apps! This is wayyyy coooler. Forget the native crap!**
 - i’d guess NME is the best choice though, for native api bindings, in case you need to access something... say the camera, maps, windowing, or whatever