This page outlines some of the less trivial issues that you may come across in your dwm travels.

(in no particular order)


### dwm does not recognise mouse buttons above Button5

This does not have anything to do with dwm, but that only buttons 1 through 5 are defined in X11:

[https://code.woboq.org/qt5/include/X11/X.h.html#255](https://code.woboq.org/qt5/include/X11/X.h.html#255)

You can define these yourself in config.h:
```c
#define Button6 6
#define Button7 7
#define Button8 8
#define Button9 9
```

or alternatively simply use the button numbers directly rather than the macro in your configuration.

-----

### dwm does not recognise XF86 buttons for audio control

You can add such keys by adding the following in your config.h:
```c
#include <X11/XF86keysym.h>
```

You may also want to consider using an external tool such as [sxhkd](https://github.com/baskerville/sxhkd) for such keybindings.

-----

### Client window shrinks or expands unexpectedly when resizing using the mouse

This can happen if you have changed the transformation matrix for your mouse using `xinput`, e.g.
```java
xinput --set-prop 'pointer:Logitech MX Master 2S' 'Coordinate Transformation Matrix' 2.4 0 0 0 2.4 0 0 0 1
```
Three known solutions for this issue:

**1)** reset the transformation matrix back to default or

**2)** use an /etc/X11/xorg.conf.d/50-mouse-acceleration.conf file containing
```
Section "InputClass"
        Identifier "g403"
        Driver "libinput"
        MatchIsPointer "yes"
        Option "AccelProfile" "flat"
        Option "AccelSpeed" "0.3"
EndSection
```
When `AccelProfile` is flat then `AccelSpeed` controls mouse sensitivity instead of acceleration. If this value is equivalent to your xinput sensitivity then this issue should go away \[[ref](https://www.reddit.com/r/suckless/comments/hmpzt2/dwm_window_shrinks_when_resizing_both_in_patched/)\].

**3)** use the [resizepoint](https://github.com/bakkeby/patches/wiki/resizepoint) patch
The issue with the client expanding or shrinking unexpectedly has to do with _warping_ the cursor to the bottom right corner (or any corner if the resizecorners patch is used) and mouse acceleration seemingly causes issues with calculating the distance between the warped mouse pointer and the client's opposite corner.

The resizepoint patch allows windows to be resized from the point you clicked, hence it does not warp the cursor and thus should not have this issue.

-----

### Steam window sliding to the bottom right corner of the screen (or Steam windows jump around when they receive focus)

This is an issue with the Steam client and seemingly has been for more than 10 years. Steam and steam windows (e.g. games) trigger a `ConfigureNotify` request every time they receive focus. More so the configure event tends to have the wrong x and y coordinates which can make floating windows jump around the screen.

There are two known solutions for this issue:

**1)** wait for Valve to fix this in the client or

**2)** take the [steam](https://github.com/bakkeby/patches/wiki/steam) patch

----

### There are shadows under the systray icons (with systray patch)

Most systray patches manage systray icons in a window separate from the bar in dwm, and just allocates free space within the bar or next to it for the systray window.

Shadows are added by the compositor, but the compositor has no way to identify this systray window hence there is no way to exclude shadows being drawn for that specific window.

To fix this you can try one of the following two methods:

**1)** add class hints that you can use in the compositor configuration when it comes to excluding shadows. In the `clientmessage` function when creating the systray window add the following code \[[ref](https://github.com/bakkeby/dwm-flexipatch/commit/d85dc0404f5542b4d9800e2db91df7a577b7f6f2)\]:
```c
	XClassHint ch = {"dwmsystray", "dwmsystray"};
	XSetClassHint(dpy, c->win, &ch);
```

It should be noted that shadows on systray icons, at least in some versions of picom (e.g. tryone's build with dual kawase blur), is thought to be one cause of dwm unexpectedly crashing.

Once the class hint is in place add this to the shadow-exclude setting in your picom.conf \[[ref](https://www.reddit.com/r/suckless/comments/hzop00/dwm_how_to_remove_picomcompton_shadow_from/)\].
```tcl
    "class_g = 'dwmsystray'",
```

**2)** alternatively try to add this to the shadow-exclude setting in your picom.conf:
```tcl
"_NET_WM_WINDOW_TYPE@:32a *= '_NET_WM_WINDOW_TYPE_DOCK'",
```

-----

### dwm sometimes crashes when first systray application starts (or first systray icon is black / not visible)

When a new systray icon is added the size / geometry of the icon is calculated to fit into the dwm bar based on the bar height. While the height of the icon is fixed the width is calculated based on the aspect ratio between the original height and width. The calculation itself is sound, but depends on sane data.

Sometimes, for reasons yet unknown, an icon may come through as having seemingly random values, e.g. height of 32708 and a width of 1369918222. In some cases such unexpectedly large values can cause dwm to crash due to calling XConfigureWindow with a negative value. In cases where this does not cause dwm to crash the issue is believed to be the cause of black or missing icons in the systray.

The fix for this is to also add a restriction on the systray icon width in function `updatesystrayicongeom` \[[ref](https://github.com/bakkeby/dwm-flexipatch/commit/f58c699dbb40293645f646f5488de81d4eb3d517)\]:
```c
	if (i->w > 2*bh)
		i->w = bh;
```

-----

### Fullscreen issues

dwm comes with fairly limited fullscreen options, but there are a few patches out there that improves on fullscreen options and behaviour in different ways.

While such patches generally work well individually they may not be fully compatible with each other or they may introduce subtle bugs or annoyances when combined.

If you have fullscreen issues in your build, then you may want to consider having a look at the [fullscreen compilation](https://github.com/bakkeby/patches/wiki/fullscreen-compilation) patch that aims to make for a less clunky experience in dwm when it comes to working with fullscreen windows.

It should be noted that while the window manager can send a signal to the client that it should go into fullscreen mode it does not necessarily mean that the client will follow suit (e.g. you still need to hit F11 in Chromium to go actual fullscreen whereas Firefox behaves as expected). Similarly some applications, e.g. Alacritty, do not handle moving a fullscreen window from one monitor to another.





