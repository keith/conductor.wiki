It's not written in JavaScript. But this pseudo-code conveys more information, so yeah.

**Valid modifiers:** `cmd` | `alt` | `ctrl` | `shift` (case insensitive)

**Valid keys:** single case insensitive character or special keys ([plus F-keys, numpad, etc. listed here](https://github.com/keith/conductor/blob/master/Conductor/Helpers/HotKey.m#L67-L123))


## Require

You can modularize your config using the `require` function. It will
load the referenced .js file and reload it if changes are detected.

~~~javascript
require('<path to some.js file>');
~~~

If the path is a relative path it's resolved relative to the (real)
location of the `.conductor.js` file. If the `.conductor.js` file is a symlink
the symlink is resolved before resolving the location of the required
file.

This feature was contributed by @pascalw.

## API

~~~java
class api
  static Hotkey bind(String key, Array<String> mods, Function callback)
  static void reload(String path)
  static void launch(String appName)
  static void alert(String message, double durationSeconds)
  static void runCommand(String commandPath, Array args)
  static void log(String message)
  static void setTint(Array red, Array green, Array blue)
end
~~~

## Window
Safe to say most of the stuff we do is in here...

~~~java
class Window
  static Window focusedWindow()
  static Array<Window> allWindows()
  static Array<Window> visibleWindows()
  static Array<Window> visibleWindowsMostRecentFirst()
  Array<Window> otherWindowsOnSameScreen()
  Array<Window> otherWindowsOnAllScreens()
end
~~~

Every screen (aka monitor or display) combines to form a giant rectangle. Every window lives in this
rectangle. So this is why window positions and sizes don't have a "screen" parameter. It's already
taken into account by the coordinates you give it. To figure out coordinates on a given screen, use
the Screen methods.

~~~java
  Rect frame()
  Point topLeft()
  Size size()
  void setFrame(Rect frame)
  void setTopLeft(Point thePoint)
  void setSize(Size theSize)
  void maximize()
  void minimize()
  void unMinimize()
  Screen screen()
  App app()
  boolean isNormalWindow()
  boolean focusWindow()
  void focusWindowLeft()
  void focusWindowRight()
  void focusWindowUp()
  void focusWindowDown()
  Array<Window> windowsToWest()
  Array<Window> windowsToEast()
  Array<Window> windowsToNorth()
  Array<Window> windowsToSouth()
  String title()
  boolean isWindowMinimized()
end
~~~

## App

~~~java
class App
  static Array<App> runningApps()
  Array<Window> allWindows()
  Array<Window> visibleWindows()
  String title()
  boolean isHidden()
  void show()
  void hide()
  int pid()
  void kill()
  void kill9()
end
~~~

## Screen

Frame sizes and get the next previous screen on a multi screen layout, get the current screen for an `Window` through the `Window` api. This also allows you to set the brightness. This is done with a number between 0 and 100. This sets the brightness for all screens.

~~~java
class Screen
  Rect frameIncludingDockAndMenu()
  Rect frameWithoutDockOrMenu()
  Screen nextScreen()
  Screen previousScreen()
  double getBrightness()
  void setBrightness(double brightness)
end
~~~

## Hotkey

A Hotkey definition which can be enabled or disabled, loop them and enable / disable en masse to do modal style control of your desktop.

~~~java
class Hotkey
  boolean enable()
  void disable()
  String key()
  Array<String> mods()
end
~~~

## Mouse Position

The position of the mouse, captured and restored to and from a `Point`
~~~java
class MousePosition
  static Point capture()
  static void  restore(Point mousePoint)
end
~~~

## Point

A simple point object for 2D coords.
~~~java
class Point
  property double x
  property double y
end
~~~

## Size

A simple 2D size object
~~~java
class Size
  property double width
  property double height
end
~~~
## Rectangle

You guessed it, a 2D oblong.

~~~java
class Rect
  property double x
  property double y
  property double width
  property double height
end
~~~
