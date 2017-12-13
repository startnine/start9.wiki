NOTE: This list is very much a work in progress, and will probably be continually updated frequently for the immediate future. Check in every now and then.


FEATURES FOR MODULE DEVELOPERS:
- [ ] A flexible, universal, generic way of handling user data, specifically:
   - All of these lists need to support the following types of information: Files/Applications, Metro/UWP Apps, Folders, and Websites
   - [ ] Pinned items
   - [ ] Most Recently Used items
   - [ ] User-defined locations
   - This system needs to be able to serve equally well for just about anything. Examples include a grid of Tiles, a Windows XP-style All Programs list, a Windows 7-esque Pinned Apps List ,a Quick Launch Toolbar, Pinned Applications on the Taskbar, and those icons found on a Dock (what are those called).
- [ ] A way to obtain Jump List information from any Application
- [ ] A way to obtain all currently open Windows
- [ ] A way to get the a thumbnail image for a Window
   - There are workarounds for doing this without DWM (needed on Windows XP), but should we attempt to integrate such a solution?
- [ ] A way to get the Icon for an Application or a Window at a given size
   - Both cases typically include atleast a 16px and 32px icon, sometimes 24px as well.
   - Windows 10's Explorer Taskbar downsamples 32px icons to 24px if no 24px icon is present.
- [ ] A way to get Live Tile info
   - [ ] Needs to support Windows 8 "Metro"/"WinRT" Apps
   - [ ] Needs to support Windows 10 UWP Apps
   - [ ] Needs to support Websites
      - This might be possible to pull off even on versions of Windows prior to 8, my (rob55rod's/Splitwirez's) research into obtaining Tile info from Websites suggests that we don't really need any undocumented stuff from Microsoft to do this or anything, and my early attempts worked identically on Windows Vista and 7 as on 8 and 10: Not very well, but better than not at all.
- [ ] A way to capture and override system Notification balloons and Toasts
   - We'll likely need one implementation for Windows XP - 8.1 and another for Windows 8 - 10.
   - To clarify, Windows 8 introduced Toasts, but still used Balloons for the majority of its notification needs, but Windows 10 dropped the Balloons entirely and shoved that functionality into the Toaster. I believe Windows 10 still includes the legacy Balloon functionality, accessible via a registry key, but from what I've heard, it was somewhat broken, and even if the features we need are intact, relying on unused functionality is a bad idea - just look at all the cases where people have found leftovers in Windows 10, only to see them removed or crippled in a future update.
   - I know this is (or atleast was) possible, as Ave's GlassToasts did it...on XP and Vista x86. As far as I'm aware, no x64 version was ever released, and I don't know if the x86 version works on x86 Windows 7 and above, but nonetheless, we atleast have hope.
   - Additionally, we need to keep in mind all of Windows 10's weird features for stuffing notifications full of buttons, progress indicators, images, and other things.
      - Perhaps there's a way we can coax Applications into providing this information even if the current OS is not Windows 10 and bring that functionality to Windows XP - 8.1 and ReactOS? I wouldn't count on it, but it would be nice.
   - Should we attempt to allow this feature to also affect popular Applications such as Steam, Skype, or Discord?
      - It'd be nice for those who use those Applications
      - But it could also be taken as favoritism or set a precedent for per-Application notification overrides, which could lead to people demanding support for some super-hacky Application that nobody uses that we can't figure out
- [ ] Command system, to allow Modules to interact with one another (think of clicking the Start Button to open the Start Menu, that's an example of what a Command would be used)
   - Keep in mind that the user needs to have control of what Command displays what Module. Hotkeys too. I have an idea in mind for the interface the user would use to hook up these Commands and Hotkeys, and will provide a mockup of that as soon as possible. Hopefully that will help to clarify the end goal.
   - If anyone has a better idea for how this interaction could be implemented, please say so.
- [ ] Skinning-related features:
   - [ ] A well-optimized, ControlTemplate-ready way to slice an image into a NineGrid and display it, which can be updated when the current skin changes.
      - Ideally this would be some kind of Brush (NineGridImageBrush, anyone?), but WPF seems to be weird about custom Brush types. Someone seems to have pulled it off though, albeit not in English: http://blog.csdn.net/xeonol/article/details/1943067 (at a glance, Google Translate seems potentially adequate, surprisingly)
   - [ ] A means of creating cursor-responsive effects, things like Windows 7's Taskbar Hottracking or the Reveal Highlight effect introduced in Windows 10's Fluent Design language. Also needs to support masks, including the above NineGrid thing.
      - It'd be nice if we could also have some degree of...how to put it...parallax effect? Imagine that the thing that follows the cursor could be set to move by any percentage of the cursor's current offset from the center of the parent control. This isn't a very good explanation, I'll see if I can figure out how to clarify better later.
- Other stuff TBD

FEATURES FOR NORMAL APPLICATION DEVELOPERS (are we even going to do this?):
- [ ] Obtaining information regarding Start9 and its presence on the system
   - [ ] Allow Applications to detect if Start9 is even installed
   - [ ] Allow Applications to detect what version of Start9 is installed (?)
   - [ ] Allow Applications to interact with Start9 Modules...? (I dream of Discord/Steam chat in a Sidebar, although it's hardly realistic to expect Discord's Devs or Valve to notice a project like this, lol)
- [ ] Full support for Live Tile info without being a WinRT/UWP App
   - Probably only through Start9's interface, but who knows?
- [ ] Full support for Windows 10-style functionally enhanced Notification balloons
   - Will probably require Start9...again...but maybe we'll be able to pull a miracle out of a hat? We'll see.
- Other stuff TBD