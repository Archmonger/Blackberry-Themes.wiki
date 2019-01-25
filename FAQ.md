### How do I use Blackberry Flat?<br/>
Installation instructions for all supported services can be found [here](https://github.com/Archmonger/Blackberry-Themes#installation).

### What is "in Organizr"?<br/>
Most BBF themes come in a In Organizr variant, which allows them to seemlessly fit in to the Organizr theme `bbf_organizr.css` and `bbf_organizr_on_top_of_burry.css` without appearing as if they are an iFramed service. This is accomplished by removing logos, modifying the navbar to a standard size, optimize the interface for SSO usage, as well as other miscellaneous in-site tweaks depending on the specific service.<br/>
On occasion, some functionality may be removed in order to maintain theme consistency and be optimized for SSO-only usage. For example in the case of Ombi, this can be seen with the removal of the login screen's rotating backgrounds, smaller navbar, deletion of the loading bar, removal of the current user's username, and removal of the log out menu.<br/>
In contrast, non-"In Organizr" versions do not remove any UI elements or features, and simply focus on theming the original page to a traditional plex-like style for more typical applications.<br/>

### My subfilter is set up exactly as above, but themes are not working?<br/>
Subfilter will not function while gzip is enabled. Please confirm whether or not gzip is enabled within nginx. If so, disable gzip.<br/>
_Note to Deluge users when subdir reverse proxying on a Windows host machine:_ Deluge on Windows currently has issues with reverse proxies. If you wish to keep deluge on your domains subdir, you will need to copy the code found in `bbf_deluge.css` to the end of deluge's default CSS file. This can be found in `C:\Program Files (x86)\Deluge\deluge-1.3.15-py2.7.egg\deluge\ui\web\css`. Alternatively, you can move Deluge to a subdomain and use subfilter as demonstrated in the [installation instructions](https://github.com/Archmonger/Blackberry-Themes#non-integrated-themes) above.<br/>

### My non-subfilter related themes are not working?<br/>
Please clear browser cache. If using Cloudflare, also clear Cloudflare cache.<br/>

### What does Blackberry Flat Plex do?<br/>
While most themes aim to plexify the user interface, that would be irrational in the case of Blackberry Flat Plex. The focus of BBF Plex is to clean up clutter from within the Plex UI, modify the navbar to better fit BBF, and create a functional mobile site. For those who do not want enhancements found in BBF Plex, such as removing the Newscast or removing navbar transparency, please use [Improved Plex Mobile CSS](https://github.com/Archmonger/Improved-Plex-Mobile-CSS).<br/>

### Where can I make theme and icon requests?<br/>
Requests can be made through [Feathub](https://feathub.com/Archmonger/Blackberry-Flat)! <br/>

### Where are the screenshots?<br/>
Images are available within the [Screenshots](https://github.com/Archmonger/Blackberry-Themes/tree/master/Screenshots) folder.<br/>

### What themes are upcoming?<br/>
BBF will focus on previously queued themes, then will transition to popularity based feathub requests.<br/>
_Theme Queue:_ Sonarr/Radarr/Lidarr/Logarr/*-arr*, Discord Titanbot.<br/>
_Icon Queue:_ Handled when requested on Feathub.

### How can I make my own BBF icons for Organizr?<br/>
A photoshop document file (PSD) is provided for users who wish to make their own icons, as opposed to requesting for an icon to be created on [Feathub](https://feathub.com/Archmonger/Blackberry-Flat). This can be found in the Blackberry Flat repository's [Extras](https://github.com/Archmonger/Blackberry-Themes/tree/master/Extras) folder.<br/>