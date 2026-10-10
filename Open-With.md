[![MobileRead][mobileread-image]][mobileread-url]
[![History][changelog-image]][changelog-url] 

## Introduction

This plugin allows you to launch external applications for editing your books in Calibre.

Common uses are to allow editing a specific format of a book in an external editor (such as to edit an EPUB in Sigil), or to edit the cover of a book in an external graphics program to crop/resize it.

## Main Features

- Launch external applications for a particular format or cover of the selected book.
- Easy to use configuration dialog accessed via right-click context menu or Preferences->Plugins
- A number of predefined default applications (per platform) for you to choose from, plus the ability to edit/add your own.
- Menu is fully customisable to change ordering, add submenus, keyboard shortcuts, images and command line arguments.
- Import and export capability for backup or sharing with other users.
- Help file web page available from the configuration dialog.

## Configuration

Access the configuration dialog via:
- Preferences -> Plugins -> User interface action -> Open With -> Customize plugin
- Open With -> Customize...

![Configuration Dialog](https://github.com/kiwidude68/calibre_plugins/raw/main/open_with/.docs/configuration.png)

## Customising the Menu

Each row in the grid in the plugin configuration dialog represents a possible menu item to include in your menu. Depending on the operating system platform that you are running Calibre on you will see a different set of default applications included with the plugin for your convenience with default application installation paths.  Or you can add your own (or edit the existing ones) as required.

The following table details each column in the grid. You can double-click any cell in the grid to edit its value. 

| Column  | Description |
| --------| ----------- |
| Active | Items ticked in this first column will appear in your menu.<br>A small selection of menu items have been ticked as a default selection to get you started.
| Title | The name to appear in the menu. Leave this blank if you want a separator row to appear between your menu items (other columns will be ignored).<br>You must have a value in this column before you can edit the later columns.<br>Erasing the value in this column will clear the other columns (as not valid for separator rows).
| Submenu | An optional sub-menu name to display this menu item within.<br>If you have many menu items you may find it more manageable to group them within sub-menus.<br>So for instance typing `Amazon` into this column for all the Amazon rows in the grid will ensure they are displayed within an `Amazon` sub-menu when the “Search the Internet” menu is expanded. 
| Format | The format of the selected book this application should be passed on the command line, such as EPUB, MOBI etc.<br>A special value of `COVER` will instead allow passing the filename of the `cover.jpg` associated with the book, such as a paint program for cropping etc.
| Image | The filename of an image icon to display next to your menu item, leave blank for no image.<br>Images for the supplied menu items are included in the plugin zip file.<br>To add your own image files, choose the **Add New Image...** menu item within the combobox.
| Application Path | The physical file path to the executable application for this menu item.<br>Included are the default paths for various applications on Windows 32-bit and 64-bit operating systems.<br>If you use different versions of the applications or a different operating system then you must edit these to suit your installed locations.<br>Double click on this cell to bring up a file chooser dialog allowing you to select the application to execute.
| Args | Optional command line arguments that are to be passed along with the filename to the application.<br>**Multiple arguments can be comma separated or spaced as of version 1.9.0**.<br>e.g. an application requiring command line switches of `-foo 100 –bar` could also use `–foo 100,-bar` specified in this column.<br><br>Arguments will be inserted before the filename by default.<br>i.e. `{Path to application} [args] {Path to book format or cover}`<br><br>Version 1.8.1 introduced the `%FILENAME%` token if you wish to change the order, 1.9.0 supports multiple books.<br>e.g. you could do args of `"%FILENAME%" "%FILENAME2%" /something`<br><br>**IMPORTANT for OSX Users:** Command line arguments for OSX applications are NOT currently supported and any specified here will be ignored.

The buttons available perform the following functions:
| Button | Description |
| -------| ----------- |
| Move Up / Move Down | Change the order the included items will appear in your menu. You can select multiple rows at once to move up and down.
| Add | Adds a blank row for you to create your own application menu link below the currently selected row.
| Delete | Allows you to remove menu items from the list completely. Although this should rarely be necessary as you can just untick an item to not display it.
| Reset to Defaults | Can be used if you want to discard all your changes and return to the plugin default menu. You will be prompted to confirm this action before proceeding, as this will remove any custom menu items or other changes you have made to ordering, names etc. Should you change your mind after the change you can cancel all changes made in the configuration dialog when you exit.
| Keyboard Shortcuts... | Launches the Calibre shortcuts dialog showing all of the available active menu items that you could apply a keyboard shortcut to along with their current settings.

![Context Menu](https://github.com/kiwidude68/calibre_plugins/raw/main/open_with/.docs/context-menu.png)

In addition there is a context menu available within the grid, offering these options:
| Context Menu Option | Description |
| --------------------| ----------- |
| Add image | Alternative way to add new images to the Calibre images repository for use by the plugin. Functionally equivalent to that in the dropdown image combo, except that if you add an image it will not change the image name selected in the dropdown values.
| Open images folder | Allows direct access to the Calibre configuration folder for your custom images. If the folder does not yet exist you are prompted if you would like to create it. 
| Import... | Allows importing of menu items from a `.owip` file, created using the **Export** menu item described below. Can be used to import menu items created by other users, or your own if you use Export to back them up. All menu items imported will be inserted below the currently selected row, along with any images they require.
| Export... | Allows you to export the selected menu item(s) to a `.owip` file, which is actually a `.zip` file with a renamed extension. All data for those selected menu items entered will be stored in the `.owip` file along with any custom images you may have added. This feature could be used to share menu items with other users, or as an alternative way to backup your menu settings.

## Custom Image Folder Location

As of Calibre 0.7.34 it became no longer necessary to copy the image files within the plugin zip to a separate resources folder, as was the case with earlier versions of plugins. Instead the images are actually read by Calibre each time it starts up from its installed copy of the plugin zip file.

If however you wish to customise the menus with your own images, these should be placed in a `\resources\images\Open With` folder within the Calibre configuration folder as described in the [Calibre help](https://manual.calibre-ebook.com/customize.html#overriding-icons-templates-et-cetera). 

You can find this directory by using:
- **Preferences -> Miscellaneous -> Open calibre configuration directory**

Alternatively you can use the **Open images folder** context menu option available in the menu items grid on the configuration dialog for this plugin.

It is quite probable you do not already have the required resource subfolder. If that is the case create the `\resources\images\Open With` subdirectory yourself.

## Adding Custom Menu Images

![Configuration Dialog](https://github.com/kiwidude68/calibre_plugins/raw/main/open_with/.docs/add-image.png)

You have three choices for how you add custom `.png` images for your menu items. Of course you can manually source them and drop them into the images folder completely outside of Calibre.

- However the easiest way is to expand the `Image` column dropdown on the configuration dialog for the plugin and select the **Add New Image...** menu option. This will show a configuration dialog allowing you to source the image:

- **From web domain favicon** - Use this option to download the image file that you see in your browser location bar/bookmarks when you navigate to a website. You might like to use this option if you want to use the company’s website icon rather than that of the executable itself. It uses a google service (http://www.google.com/s2/favicons?domain=xxx) which returns the image as a png file for you to save. You just need to type the top level domain name such as `www.google.com` or `www.amazon.com` along with the name to save it as.
- **From .png file** - Allows you to copy a `.png` file from your local drives to the correct Calibre location for you. You could either capture the icon using a screenshot and editing within a graphics program, or extract the icon using specialised software to export it as a `.png` file.

## Backing Up Your Settings

Menu items are persisted into a `open_with.json` file located within the calibre configuration directory for plugins (see above). So if you backup your Calibre configuration directory these settings will be included. Along with all your other Calibre preferences.

You may also chose to use the **Export...** right click feature to save your settings in a `.owip` file that can be re-imported at any time.

## Known Issues

- Calibre decides on startup whether to scan the `resources\images` folder for custom images only if that folder exists at that time. The very first time you add a custom image using this plugin it will create this directory for you if it does not exist. However in that one scenario you will need to restart Calibre before any custom images you add will be displayed within Calibre. If the directory already exists when Calibre starts, then any new images you add will be displayed immediately. This limitation is by design for performance reasons.
- Retrieving the favicon for a website using Google’s service (as done underneath the covers by this plugin) will lose any transparency for the image. If the icon is a 16x16 coloured square this is unimportant, however icons that are “shaped” with a transparent background will instead have a white background. If this is important to you either edit the downloaded `.png` manually to erase the background or download it by looking at the web page source code.
- Command line arguments for OSX users are ignored. I don’t have an OSX system to test them out and the way of launching applications differs from other operating systems. If an OSX developer out there is willing to supply the necessary code changes I will be happy to add support for them.

## Donations

If you enjoy my calibre plugins or extensions, please feel free to show your appreciation!

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)][donate-url]

[paypal.me/kiwicalibre][donate-url]

[donate-url]: https://www.paypal.me/kiwicalibre

[mobileread-image]: https://img.shields.io/badge/MobileRead-Plugin%20Thread-blue?logo=data:image/x-icon;base64,AAABAAEAEBAAAAEAIABoBAAAFgAAACgAAAAQAAAAIAAAAAEAIAAAAAAAQAQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAns32/zqT5v8SeeD/Enng/xJ54P8SeeD/LYvl/3+78v8AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAZazv/xJ54P8SeeD/Enng/zqT5v9Jm+n/HoLi/xJ54P8SeeD/OpPm/wAAAAAAAAAAAAAAAAAAAAAAAAAAzub7/xJ54P8SeeD/Enng/4/D9P/p6en/0tLS/8Tc8P8SeeD/Enng/xJ54P+Pw/T/AAAAAAAAAAAAAAAAAAAAAL3e+v8SeeD/Enng/xJ54P+93vr/Wlpa/zc3N/8AAAAAEnng/xJ54P8SeeD/f7vy/wAAAAAAAAAAAAAAAAAAAAAAAAAAHoLi/xJ54P8SeeD/T3+r/yQkJP9+jpz/Zazv/xJ54P8SeeD/Enng/73e+v8AAAAAAAAAAAAAAAAAAAAAz8Kt/66uof+Gj4L/ho+C/5SKb/+Vh2j/ho+C/4aPgv+Gj4L/ho+C/5OVgv+6qYP/yryi/wAAAAAAAAAAp5BW/6eQVv+nkFb/p5BW/6eQVv+nkFb/p5BW/6eQVv+nkFb/p5BW/6eQVv+nkFb/p5BW/6eQVv8AAAAA6ePb46eQVv+nkFb/p5BW/6eQVv+nkFb/xLWY/8/Crf/Pwq3/vq6N/7qogv+6qIL/uqiC/7qogv+nkFb/5uDW/+bg1v+nkFb/p5BW/6eQVv+nkFb/p5BW/+zn4f///////////8zMzP92dnb/VFRU/9nZ2f//////taJ5/8/Crf/m4Nb/p5BW/6eQVv+nkFb/p5BW/6eQVv/m4Nb////////////MzMz/k5OT/8zMzP/z8/P//////8S1mP/EtZj/5uDW/6eQVv+nkFb/p5BW/6eQVv+nkFb/oZ6Z/5OTk//m5ub/////////////////8/Pz/3Z2dv9xcHD/j4h7/9rRwf+nkFb/p5BW/6eQVv+nkFb/VVNP/8zMzP/z8/P/dnZ2/9nZ2f///////////5OTk//z8/P//////3Rxa//Pwq3/p5BW/6eQVv+nkFb/p5BW/2FgYP///////////76+vv/MzMz///////////+ioqL/oqKi/76+vv91b2X/z8Kt/6eQVv+nkFb/p5BW/6eQVv+JfWX/bGtq/4WFhf+FhYX//////////////////////76+vv++vr7/taJ5/8/Crf+nkFb/p5BW/6eQVv+nkFb/p5BW/8m7ov//////+Pb1/+bg1v/g2Mz/z8Kt/8/Crf+6qIL/uqiC/6eQVv/m4Nb/uqmD/7qpg/+nkFb/p5BW/6eQVv+nkFb/rZZh/7qpg/+/r43/z8Kt/8/Crf/m4NYd5uDWVQAAAAAAAAAA8A8AAOAHAADAAwAAwEMAAOADAADAAQAAgAEAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAMAAA==
[mobileread-url]: https://www.mobileread.com/forums/showthread.php?t=118761

[changelog-image]: https://img.shields.io/badge/History-CHANGELOG-blue.svg
[changelog-url]: https://github.com/kiwidude68/calibre_plugins/blob/main/open_with/CHANGELOG.md