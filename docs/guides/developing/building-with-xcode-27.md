---
sidebar_position: 4.5
title: Building for iOS with Xcode 27
---

# Building for iOS with Xcode 27

Apps built with the Xcode 27 SDK have to use UIKit's **scene life cycle**. On iOS 27, UIKit stops an app that doesn't as soon as it launches, with `EXC_BREAKPOINT` in `UIKitCore`:

```
___UIApplicationEvaluateRuntimeIssueForNoSceneLifecycleAdoption_block_invoke
```

MonoGame makes its window without a scene, so a Cocos2D-Mono game adopts scenes in its own `Program.cs`. It takes the two changes below. A game built with Xcode 26 launches without them.

:::note
UIKit's scenes aren't cocos2d's scenes. A UIKit scene (`UIWindowScene`) holds an app's windows. It has nothing to do with `CCScene` or `CCDirector`.
:::

:::caution Mac Catalyst
Mac Catalyst apps built with Xcode 27 are stopped at launch on macOS 27 too, but this guide doesn't cover them yet: in a scene, MonoGame's window keeps the size of the Mac's screen instead of the scene's. For now, leave a Mac Catalyst head on its old app delegate, don't add the scene manifest to its `Info.plist`, and build it with Xcode 26. If it shares `Program.cs` with the iOS head, keep the whole old app delegate for Mac Catalyst, `FinishedLaunching` included:

```csharp
#if MACCATALYST
    [Register("AppDelegate")]
    class Program : UIApplicationDelegate
    {
        // Your old Main, FinishedLaunching and other overrides, unchanged.
    }
#else
    class Program : UIResponder, IUIApplicationDelegate, IUIWindowSceneDelegate
    {
        // The class from step 1.
    }
#endif
```

:::

## 1. Make `Program` the scene delegate too

Replace your app delegate with a class that's both the app delegate and the scene delegate. This is the iOS template's `Program.cs` from Cocos2D-Mono 2.11.0. Change `MyGame.iOS` and `Game1` to your own namespace and game class:

```csharp
using Foundation;
using UIKit;

namespace MyGame.iOS
{
    class Program : UIResponder, IUIApplicationDelegate, IUIWindowSceneDelegate
    {
        private static Game1 game;

        static void Main(string[] args)
        {
            UIApplication.Main(args, null, typeof(Program));
        }

        [Export("application:configurationForConnectingSceneSession:options:")]
        public UISceneConfiguration GetConfiguration(UIApplication application, UISceneSession connectingSceneSession, UISceneConnectionOptions options)
        {
            var configuration = new UISceneConfiguration("Default Configuration", connectingSceneSession.Role);

            if (connectingSceneSession.Role == UIWindowSceneSessionRole.Application)
            {
                configuration.DelegateType = typeof(Program);
            }

            return configuration;
        }

        [Export("scene:willConnectToSession:options:")]
        public void WillConnect(UIScene scene, UISceneSession session, UISceneConnectionOptions connectionOptions)
        {
            if (scene is not UIWindowScene windowScene || session.Role != UIWindowSceneSessionRole.Application)
            {
                return;
            }

            bool firstRun = game == null;
            game ??= new Game1();

            var window = game.Services.GetService<UIWindow>();
            window.WindowScene = windowScene;

            if (firstRun)
            {
                game.Run();
            }
            else
            {
                window.MakeKeyAndVisible();
            }
        }
    }
}
```

What each part does:

- **`Main`** passes the class itself to UIKit as the app delegate. The old `[Register("AppDelegate")]` attribute and the `FinishedLaunching` override go.
- **`GetConfiguration`** tells UIKit which class looks after each new scene. Only a scene with the application role gets `Program`. The game has one window, and a scene for another role, such as an external display's, would otherwise take it from the device.
- **`WillConnect`** makes the game the first time the app's scene connects. MonoGame makes its window when the `Game` is made, so the window joins the scene after that, and before `Run` shows it. UIKit can connect the app's scene again after it has disconnected it, for example after the app has spent a long time in the background. The game is still running then, so its window joins the new scene and is shown again.

## 2. Add a scene manifest to `Info.plist`

Add an empty `UIApplicationSceneManifest`. `GetConfiguration` supplies the configuration, so the manifest needs nothing in it:

```xml
<key>UIApplicationSceneManifest</key>
<dict/>
```

## What else changes

- **No `Window` property.** If your app delegate has a `Window` property, don't carry it over to `Program`. `IUIApplicationDelegate` and `IUIWindowSceneDelegate` both declare `Window`, and .NET for iOS can't register one property for both: a build for a device stops with error `MT4127`, and in the simulator the app aborts as it launches. If you need to keep a window of your own, keep it in a field.
- **App delegate methods.** UIKit still calls the app delegate's launch-time and other app-level methods, such as `application:didFinishLaunchingWithOptions:`, `applicationDidReceiveMemoryWarning:` and `applicationWillTerminate:`. `Program` no longer inherits from `UIApplicationDelegate`, so implement the ones you need as methods with their `[Export]` selectors, as `GetConfiguration` does. Code that sets up windows, or the game, belongs in `WillConnect`.
- **Foreground and background.** In an app with scenes, UIKit doesn't call the app delegate's `applicationDidBecomeActive:`, `applicationWillResignActive:`, `applicationDidEnterBackground:` or `applicationWillEnterForeground:`. It calls the scene delegate's `sceneDidBecomeActive:`, `sceneWillResignActive:`, `sceneDidEnterBackground:` and `sceneWillEnterForeground:` instead. Move code from those overrides, such as saving the game when it goes to the background, either to those scene delegate methods or to your `CCApplication` subclass's `ApplicationDidEnterBackground` and `ApplicationWillEnterForeground`. The engine calls those two from MonoGame's `Game.Deactivated` and `Game.Activated`, on every platform.
- **Opening URLs.** In an app with scenes, UIKit sends a URL to the scene delegate, not to the app delegate's `OpenUrl`. While the scene is connected, the URL arrives in `scene:openURLContexts:`. A URL that launches the app, or connects its scene again, arrives in `WillConnect`'s `connectionOptions.UrlContexts` instead, so handle it there too.
- **Text fields.** From 2.11.0, `CCTextFieldTTF` shows its keyboard dialog itself on iOS, so the dialog works in an app with scenes. Earlier versions call MonoGame's `KeyboardInput.Show`, which in MonoGame 3.8.6.1 uses `UIAlertView`, and UIKit doesn't allow that in an app with scenes. If your game calls `KeyboardInput.Show` or `MessageBox.Show` itself, they have the same problem until a MonoGame release has MonoGame's fix. So far only 3.8.7-preview.1 has it.

## Checking it

Build with Xcode 27 and run the game in an iOS 27 simulator. Then check that sending it to the background and back pauses and resumes it, as before.

When UIKit makes a new scene session, such as on the game's first launch, it logs `Info.plist contained no UIScene configuration dictionary (looking for configuration named "Default Configuration")` as an error. That's expected: `GetConfiguration` makes the configuration in code, and `Info.plist` doesn't define one. The game runs normally.

Apple's [TN3187: Migrating to the UIKit scene-based life cycle](https://developer.apple.com/documentation/technotes/tn3187-migrating-to-the-uikit-scene-based-life-cycle) has the background.
