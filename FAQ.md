### How do I use Blackberry Themes?<br/>
You can click on an install button on theme within the readme to view installation instructions, which will lead you to the corresponding Wiki page. For example, installation instructions for Blackberry Flat can be found [here](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions:-Blackberry-Flat).

### Where are the screenshots?<br/>
Images are available within the [Screenshots](https://github.com/Archmonger/Blackberry-Themes/tree/master/Screenshots) folder.<br/>

### What is "in Organizr"?<br/>
Short Answer: Normal themes are intended to be used standalone. "In Organizr" themes are for use only in Organizr.<br/>

Long Answer: Most themes come in a In Organizr variant, which allows them to seemlessly fit in to their corresponding Organizr theme. When using these themes together, the result is the service will appear as if it is not an iFramed web application. This is accomplished by removing logos, modifying the navbar to a smaller size, optimizing the interface for SSO usage (if the service supports SSO by Organizr), as well as other miscellaneous in-site tweaks depending on the specific service.<br/>

On occasion, functionality may be removed in order to maintain visual consistency and be optimized for Organizr SSO in an iFrame. For example in the case of Ombi, this can be seen with the removal of the login screen's rotating backgrounds, smaller navbar, deletion of the loading bar, removal of the current logged in username, and removal of the log out menu.<br/>

In contrast, non-"In Organizr" versions do not remove any UI elements or features, and simply focus on visually theming the page for more typical applications.<br/>

### What is "Minimal Edition"?<br/>
Our Organizr themes have a "Minimal Edition" variant which aims to make Organizr as small and unobtrusive as possible. Additionally, we have several [Extras](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions#extras) which further adds minimalist features specific only to our "Minimal Edition" themes. Such as, adding sidebar tooltips, completely removing the top navbar.<br/>

### What does Blackberry Flat Plex do?<br/>
While most Blackberry Flat themes aim to plexify the user interface, that would be irrational in the case of Blackberry Flat Plex. The focus of BBF Plex is to clean up clutter from within the Plex UI, modify the navbar to better fit BBF, and create a functional mobile site.<br/>

### Where can I make theme and icon requests?<br/>
Requests can be made through [Feathub](https://feathub.com/Archmonger/Blackberry-Themes)! <br/>

### Can I make my own BBF icons for Organizr?<br/>
A photoshop document file (PSD) is provided for users who wish to make their own icons, as opposed to requesting for an icon to be created on [Feathub](https://feathub.com/Archmonger/Blackberry-Flat). This can be found in the Blackberry Flat repository's [Extras](https://github.com/Archmonger/Blackberry-Themes/tree/master/Extras) folder.<br/>

### My subfilter is set up exactly as shown, but themes are not working!<br/>
_Deluge:_ <br/>
Deluge on Windows currently has issues with reverse proxies in web subdirectories (ex. mydomain.com/Deluge). It is recommended that you move Deluge to a subdomain (ex. deluge.mydomain.com) and use subfilter as demonstrated in the [installation instructions](https://github.com/Archmonger/Blackberry-Themes#non-integrated-themes). If you wish to keep deluge on your domain's subdir, you will need to copy the code found in your desired Blackberry Themes CSS file to the end of deluge's default CSS file. This can be found in `C:\Program Files (x86)\Deluge\deluge-1.3.15-py2.7.egg\deluge\ui\web\css`. <br/>

_qBittorrent:_ <br/>
qBittorrent has a Content Security Policy (CSP) that prevents style sheets from external sources. In order to fix this, you'll need to disable CSP by adding `proxy_hide_header  Content-Security-Policy;` above your subfilter statement.<br/>

_Other:_ <br/>
Users have reported that subfilter will not function while [gzip is enabled](https://til.hashrocket.com/posts/7ktzgumkmp-subfilter-proxypass-requires-no-gzip-encoding). Please confirm whether or not gzip is enabled within nginx. If so, attempt disabling gzip and refresh your nginx configuration.<br/>

If you cannot seem to figure out installation, visit us on [Discord](https://discord.gg/sfjkDaM) and make a post in the `#Support` channel!

### My non-subfilter related themes are not working?<br/>
Please clear browser cache. If using Cloudflare, also clear Cloudflare cache.<br/>

### Does the Theme Installer work on LAN (without a reverse proxy)?<br/>
Unfortunately, around the beginning of 2020 all major browsers have implemented security changes. These new security changes prevent the Theme Installer from working on LAN. I have not been able to determine a workaround.

So, for now a reverse proxy is required for theme installer to work.<br/>