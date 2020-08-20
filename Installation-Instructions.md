## Outline
- Theme Installation
  - [Standard Installation Method - For Organizr Tabs](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#standard-installation-method---for-organizr-tabs)
  - [Blackberry Theme Installer - For Organizr Tabs](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#blackberry-theme-installer-method---for-organizr-tabs)
  - [Standard Installation Method - For Standalone Services](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#standard-installation-method---for-standalone-services)
- [Extras](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#extras)
<hr/>
<br/>

## Standard Installation Method - For Organizr Tabs
### [Plex](https://www.plex.tv/), [Synclounge](https://github.com/samcm/synclounge), [Deluge](https://deluge-torrent.org/), [Jackett](https://github.com/Jackett/Jackett), [Tautulli](https://tautulli.com/), [Filebrowser](https://filebrowser.github.io/), [Sonarr](https://sonarr.tv/), [Radarr](https://radarr.video/), [qBittorrent](https://www.qbittorrent.org/), [NZBHydra](https://github.com/theotherp/nzbhydra2)
For services that don't allow native CSS themes you must use [Nginx](https://nginx.org/en/download.html) to run these services behind a reverse proxy, then use subfilter (http_sub_module) to inject CSS and Javascript.

Navigate through the [themes](https://github.com/Archmonger/Blackberry-Themes/tree/master/Themes) directory and decide on a theme that is compatible with your web application. Look at the example block below and change `https://archmonger.github.io/Blackberry-Themes/Themes/<THEME-NAME>/<SERVICE-NAME>_in_organizr.css` to fit your selected theme.
##### Example: Blackberry Flat for Ombi in Organizr
```nginx
proxy_set_header Accept-Encoding "";
sub_filter '</head>' '<link rel="stylesheet" type="text/css" href="https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/ombi_in_organizr.css"> </head>';
sub_filter '</body>' '<script language="javascript" src="https://archmonger.github.io/Blackberry-Themes/Extras/in_organizr_background_fix.js"></script> </body>';
sub_filter_once on;
```
##### Example: Blackberry Abyss for Filebrowser in Organizr
```nginx
proxy_set_header Accept-Encoding "";
sub_filter '</head>' '<link rel="stylesheet" type="text/css" href="https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Abyss/filebrowser_in_organizr.css"> </head>';
sub_filter '</body>' '<script language="javascript" src="https://archmonger.github.io/Blackberry-Themes/Extras/in_organizr_background_fix.js"></script> </body>';
sub_filter_once on;
```
If you wish to see a sample Nginx server block for reference, [click here](https://github.com/Archmonger/Blackberry-Themes/wiki/Sample-Nginx-Subfilter-Block).

### [Ombi](https://github.com/tidusjar/Ombi)
1) Navigate to Settings > Configuration > Customization > Custom CSS.<br/>
2) Paste in a stylesheet import statement for your chosen [theme](https://github.com/Archmonger/Blackberry-Themes/tree/master/Themes) at the **top** of the text box. _For example:_
   * `@import "https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Hearth/ombi_in_organizr.css";`<br/>
   * `@import "https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Vanta/ombi_in_organizr.css";`<br/>
3) Edit your Nginx configuration to use the [background fixer](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#in-organizr-background-fixer).
##### Example: Background Fixer for Ombi
```nginx
proxy_set_header Accept-Encoding "";
sub_filter '</body>' '<script language="javascript" src="https://archmonger.github.io/Blackberry-Themes/Extras/in_organizr_background_fix.js"></script></body>';
sub_filter_once on;
```
_Note: Make sure to have Settings > Configuration > Customization > Preset Themes set to `Please Select` (disabled)._

### [Looking for Organizr? Click here.](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#organizr-v2)

<br/>
<br/>
<br/>
<br/>

## Blackberry Theme Installer Method - For Organizr Tabs
You can install themes, such as our _In Organizr_ variants, on Organizr tabs through custom JavaScript. Utilizing this method allows for our _In Organizr_ customization to only be applied while you are within Organizr. 

**This will only work with tabs that are hosted on the same domain as Organizr. Subdomains do not work.** If using subdomains you must either switch to subdirectories, or install these themes using alternate methods. If you are already using subfilter to theme the webpage, use the [theme replacer](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#blackberry-theme-replacer) instead.

1) Navigate to Settings > Customize > Appearance > Custom JavaScript
2) Paste in a JavaScript getScript statement for your chosen [theme](https://github.com/Archmonger/Blackberry-Themes/tree/master/Themes).

##### Example: Blackberry Shadow for Filebrowser in Organizr _and_ Blackberry Flat for Deluge in Organizr
```js
$.getScript('https://archmonger.github.io/Blackberry-Themes/Extras/theme_installer.js', function(){
    // First variable: Organizr tab name (case sensitive).
    // Second variable: Theme link or theme name (case insensitive).

    // Installation of Blackberry Amethyst Filebrowser in Organizr
    themeInstaller("Filebrowser","blackberry amethyst filebrowser in organizr");

    // You can also use this for multiple themes at once!
    // Installation of Blackberry Dreamscape Deluge
    themeInstaller("Deluge","blackberry dreamscape deluge");

    // Also has the ability to install any theme from a URL!
    themeInstaller("Sonarr","https://gilbn.github.io/theme.park/CSS/themes/sonarr/plex.css");
});
```

<br/>
<br/>
<br/>
<br/>

## Standard Installation Method - For Standalone Services
### [Plex](https://www.plex.tv/), [Synclounge](https://github.com/samcm/synclounge), [Deluge](https://deluge-torrent.org/), [Jackett](https://github.com/Jackett/Jackett), [Tautulli](https://tautulli.com/), [Filebrowser](https://filebrowser.github.io/), [Sonarr](https://sonarr.tv/), [Radarr](https://radarr.video/), [qBittorrent](https://www.qbittorrent.org/), [NZBHydra](https://github.com/theotherp/nzbhydra2)
For services that don't allow native CSS themes you must use [Nginx](https://nginx.org/en/download.html) to run these services behind a reverse proxy, then use subfilter (http_sub_module) to inject CSS.

Navigate through the [themes](https://github.com/Archmonger/Blackberry-Themes/tree/master/Themes) directory and decide on a theme that is compatible with your web application. Look at the example block below and change `https://archmonger.github.io/Blackberry-Themes/Themes/<THEME-NAME>/<SERVICE-NAME>.css` to fit your selected theme.
##### Example: Blackberry Flat for Ombi
```nginx
proxy_set_header Accept-Encoding "";
sub_filter '</head>' '<link rel="stylesheet" type="text/css" href="https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/ombi.css"> </head>';
sub_filter_once on;
```
##### Example: Blackberry Abyss for Filebrowser
```nginx
proxy_set_header Accept-Encoding "";
sub_filter '</head>' '<link rel="stylesheet" type="text/css" href="https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Abyss/filebrowser.css"> </head>';
sub_filter_once on;
```
If you wish to see a sample Nginx server block for reference, [click here](https://github.com/Archmonger/Blackberry-Themes/wiki/Sample-Nginx-Subfilter-Block).

### [Ombi](https://github.com/tidusjar/Ombi)
1) Navigate to Settings > Configuration > Customization > Custom CSS.<br/>
2) Paste in a stylesheet import statement for your chosen [theme](https://github.com/Archmonger/Blackberry-Themes/tree/master/Themes) at the **top** of the text box. _For example:_
   * `@import "https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Hearth/ombi.css";`<br/>
   * `@import "https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Vanta/ombi.css";`<br/>

_Note: Make sure to have Settings > Configuration > Customization > Preset Themes set to `Please Select` (disabled)._

### [Organizr V2](https://github.com/causefx/Organizr)
1) Navigate to Settings > Customize > Custom CSS.<br/>
2) Paste in a stylesheet import statement for your chosen [theme](https://github.com/Archmonger/Blackberry-Themes/tree/master/Themes) at the **top** of the text box. _For example:_<br/>
   * `@import "https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Shadow/organizr_minimal_edition.css";`<br/>
   * `@import "https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Royal/organizr.css";`<br/>
3) Navigate to Settings > Customize > Colors and Themes.<br/>
4) Ensure Theme is set to `Organizr` and Style is set to `Dark`.<br/>
5) Navigate to Settings > Customize > Notifications.<br/>
6) Change type to `lzi`.<br/>

_Note: Organizr Minimal Edition performs various enhancements to appeal to a minimalistic aesthetic. It is recommended to use this alongside all available Minimal Edition [Extras](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#extras)_

**_Optional:_ Suggestions for Better Visual Styling**
* Enable `Minimal Login Screen` (Settings > Customize > Login Page).
* Enable `Alternate Homepage Titles` (Settings > Customize > Options).
* Consider using some [extras](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#extras), such as Organizr custom icons!
* Consider following the [Organizr Suggested Configuration](https://github.com/Archmonger/Blackberry-Themes/wiki/Suggested-Organizr-Configuration).

<br/>
<br/>
<br/>
<br/>

## Extras

### [Organizr Minimal Edition Tooltips](https://github.com/Archmonger/Blackberry-Themes/blob/master/Extras/organizr_minimal_edition_tooltips.js)
Adds tooltips on hover to the Organizr sidenav. Organizr Minimal Edition themes automatically prevents the sidenav from expanding on hover. In order to see tab names, it is recommended you follow these steps. This **must** be used with an Organizr Minimal Edition theme.<br/>
1) Navigate to Settings > Customize > Custom Javascript.<br/>
2) Paste in `$.getScript('https://archmonger.github.io/Blackberry-Themes/Extras/organizr_minimal_edition_tooltips.js');`<br/>

### [Organizr Minimal Edition Remove Top Navbar](https://github.com/Archmonger/Blackberry-Themes/blob/master/Extras/organizr_minimal_edition_tooltips.js)
Removes the Organizr top navbar and pushes the refresh button and profile icon into the sidenav. This **must** be used with an Organizr Minimal Edition theme.<br/>
1) Navigate to Settings > Customize > Custom Javascript.<br/>
2) Paste in `$.getScript('https://archmonger.github.io/Blackberry-Themes/Extras/organizr_minimal_edition_remove_topnav.js');`<br/>

### [Organizr Minimal Edition Sidenav Button](https://github.com/Archmonger/Blackberry-Themes/blob/master/Extras/organizr_minimal_edition_sidenav_button.js)
Replaces the "hamburger" style sidenav button with a 4-cube grid. When using Organizr Minimal Edition, this will only be displayed on mobile.<br/>
1) Navigate to Settings > Customize > Custom Javascript.<br/>
2) Paste in `$.getScript('https://archmonger.github.io/Blackberry-Themes/Extras/organizr_minimal_edition_sidenav_button.js');`<br/>

### [Organizr](https://github.com/causefx/Organizr) [Custom Icons](https://github.com/Archmonger/Blackberry-Themes/tree/master/Icons)
Custom icon packs for you to use as your tab image within Organizr.<br/>
1) Navigate to Settings > Tab Editor > Tabs.<br/>
2) On each individual tab, click `Edit`.<br/>
3) For `Tab Image`, paste in a link to the theme and icon you choose. A list of icons is available within each [theme's](https://github.com/Archmonger/Blackberry-Themes/tree/master/Themes) individual `Icons` folder. _For example:_<br/>
   * `https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Royal/Icons/tautulli.png`<br/>
   * `https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/Icons/ombi.png`<br/>

### [Organizr Stylized Sidenav Logout Button](https://github.com/Archmonger/Blackberry-Themes/blob/master/Extras/bbf_organizr_logout_button.css)
This changes the sidenav logout button to follow your theme's icon pack. By default, BBF Organizr Minimal Edition automatically deletes the sidenav logout button. This is due to the fact that a logout button is already present in the user dropdown menu. However, the sidenav logout button will be automatically re-enabled when following the instructions below.<br/>
1) Navigate to Settings > Customize > Custom CSS.<br/>
2) Paste in a style sheet import statement for your chosen [theme](https://github.com/Archmonger/Blackberry-Themes/tree/master/Themes) at the **top** of the text box. _For example:_<br/>
   * `@import "https://archmonger.github.io/Blackberry-Themes/Extras/Logout/flat.css";`<br/>
   * `@import "https://archmonger.github.io/Blackberry-Themes/Extras/Logout/shadow.css";`<br/>

### [In Organizr Background Fixer](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#example-blackberry-flat-for-ombi-in-organizr)
In Organizr themes remove the background image in order to create a more consistent aesthetic when inside of Organizr. This background fixer will automatically re-enable the background image when you open your tab outside of Organizr. Not having a background becomes an issue when you also periodically view your tabs outside of Organizr. The background fixer javascript needs to be added on every tab via subfilter. See the [in Organizr installation instructions](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#example-blackberry-flat-for-ombi-in-organizr) to see how it's installed.

### [Blackberry Theme Installer](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#blackberry-theme-installer-method---for-organizr-tabs)
Install themes on to Organizr tabs with ease! Simple to use and works with any theme, even if they are not hosted by Blackberry Themes. View our instructions [here](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#blackberry-theme-installer-method---for-organizr-tabs).

_Note: Does not work with subdomains, only with subdirectories._

### [Blackberry Theme Replacer](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#blackberry-theme-replacer)
Replaces existing themes on to Organizr tabs with ease. You no longer have to modify your Nginx subfilter to test a Blackberry Theme! Works with any theme, even if they are not hosted by Blackberry Themes. Makes it easier to test new themes without having to edit Nginx configuration files.
##### Example: Removing Blackberry Shadow for Filebrowser _and_ Installing Blackberry Vanta in Organizr
```js
$.getScript('https://archmonger.github.io/Blackberry-Themes/Extras/theme_replacer.js', function() {
	// First variable: Organizr tab name (case sensitive).
	// Second variable: Theme link or theme name to install (case insensitive).
	// Third variable: CSS file link or file name of theme to be removed (case sensitive).

	// Here we remove the currently existing Blackberry standalone filebrowser theme to install an In Organizr version
	themeReplacer("Filebrowser", "blackberry filebrowser in organizr", "filebrowser.css");

	// Second example using a link on either categories.
	themeReplacer("Sonarr", "https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Royal/sonarr.css",
		"https://gilbn.github.io/theme.park/CSS/themes/sonarr/plex.css");
});
```
_Note: Does not work with subdomains, only with subdirectories._<br/>

### [Blackberry Icon Replacer](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#blackberry-icon-replacer)
For use in testing out different icon packs. Replace existing icons with ease!
##### Example: Swapping Vanta icons with Hearth icons
```js
$.getScript('https://archmonger.github.io/Blackberry-Themes/Extras/icon_replacer.js', function() {
	// First variable: Name of the icon theme you are currently using
	// Second variable: Name of the theme you want to test out
	iconReplacer("Vanta", "Hearth");
});
```

### [Improved Plex Mobile](https://github.com/Archmonger/Improved-Plex-Mobile)
Improves the site for better plex mobile use. All Plex themes within our repository already contain the pre-requisite CSS needed for Plex mobile. However, you'll need to add a META tag to your nginx subfilter to see those results. 
##### Example: Improved Plex Mobile with Blackberry Flat Plex
```nginx
proxy_set_header Accept-Encoding "";
sub_filter '</head>' '<meta name="viewport" content="width=device-width, initial-scale=1"></meta> <link rel="stylesheet" type="text/css" href="https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/ombi_in_organizr.css"> </head>';
sub_filter '</body>' '<script language="javascript" src="https://archmonger.github.io/Blackberry-Themes/Extras/in_organizr_background_fix.js"></script> </body>';
sub_filter_once on;
```
