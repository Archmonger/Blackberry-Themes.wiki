### [Non-Integrated Themes](http://nginx.org/en/docs/http/ngx_http_sub_module.html)<br/>
#### [Plex](https://www.plex.tv/), [Synclounge](https://github.com/samcm/synclounge), [Deluge](https://deluge-torrent.org/), [Jackett](https://github.com/Jackett/Jackett), [Tautulli](https://tautulli.com/)<br/>
For services that don't allow native CSS themes you must use [Nginx](https://nginx.org/en/download.html) to run these services behind a reverse proxy, then edit your configuration to inject CSS. This can be accomplished with sub_filter (http_sub_module). Replace the `XXXXX` with the name of the theme you are using, which can be found by looking through this repository. `In Organizr` variants are available for most CSS files.<br/>
```
proxy_set_header Accept-Encoding "";
sub_filter '</head>' '<link rel="stylesheet" type="text/css" href="https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/bbf_XXXXX.css"> </head>';
sub_filter_once on;
```
### [Ombi](https://github.com/tidusjar/Ombi)<br/>
1) Navigate to Settings > Configuration > Customization > Custom CSS.<br/>
2) Paste in `@import "https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/bbf_ombi.css";`. If using Organizr, change `bbf_ombi.css` to `bbf_ombi_in_organizr.css`.<br/>

_Note: Make sure to have Settings > Configuration > Customization > Preset Themes set to `Please Select` (disabled)._<br/>

### [Filebrowser](https://filebrowser.github.io/)<br/>
1) Navigate to Settings > Profile Settings > Custom Stylesheet.<br/>
2) Paste in `@import "https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/bbf_filebrowser.css";` at the **top** of the text box. If using Organizr, change `bbf_filebrowser.css` to `bbf_filebrowser_in_organizr.css`.<br/>

### [Organizr V2](https://github.com/causefx/Organizr)
1) Navigate to Settings > Customize > Custom CSS.<br/>
2) Paste in `@import "https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/bbf_organizr.css";` at the **top** of the text box.<br/>
3) Navigate to Settings > Customize > Colors and Themes.<br/>
4) Ensure Theme is set to `Organizr` and Style is set to `Dark`.<br/>

**_Optional:_ Better Styling**<br/>
1) Navigate to Settings > Customize > Login Page.<br/>
2) Enable `Minimal Login Screen`.<br/>
3) Navigate to Settings > Customize > Options.<br/>
4) Enable `Alternate Homepage Titles`.<br/>
5) Navigate to Settings > Customize > Notifications.<br/>
6) Change type to `lzi`.<br/>
7) Consider using [BBF Organizr Custom Icons](https://github.com/Archmonger/Blackberry-Themes#organizr-custom-icons).

### [Organizr V2 On Top of Burry](https://github.com/Burry/organizr-v2-plex-theme)<br/>
1) Navigate to Settings > Customize > Marketplace.<br/>
2) Install `Plex Theme` by Grant Burry.<br/>
3) Navigate to Settings > Customize > Colors & Themes > Theme.<br/>
4) Select `Plex`.<br/>
5) Navigate to Settings > Customize > Custom CSS.<br/>
6) Paste in `@import "https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/bbf_organizr_on_top_of_burry.css";` at the **top** of the text box. <br/>

_Note: Make sure NOT to change i=40 to i=60, as Burry recommends. If you have done so already, please revert. Docker users must use `organizrtools/organizr-v2:latest` and install Burry's theme from the marketplace._<br/>

### [Organizr](https://github.com/causefx/Organizr) [Custom Icons](https://github.com/Archmonger/Blackberry-Themes/tree/master/Icons)<br/>
1) Navigate to Settings > Tab Editor > Tabs<br/>
2) On each individual tab, click `Edit`.<br/>
3) For `Tab Image`, paste in `https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/Icons/bbf_XXXXX.png`. Replace the `XXXXX` with the name of the icon you are using, which can be found by looking through this repository's [Icons](https://github.com/Archmonger/Blackberry-Themes/tree/master/Icons) folder. A preview image containing all icons is available within this repository's [Screenshots](https://github.com/Archmonger/Blackberry-Themes/blob/master/Screenshots) folder.<br/>

**_Optional:_ Stylized Sidenav Logout Button**<br/>
By default, all Blackberry themes automatically delete the sidenav logout button. This is due to the fact that a logout button is already present in the user dropdown menu, and therefore the sidnav button can be considered redundant. However, the sidenav logout button is automatically re-enabled when following the instructions below.<br/>
1) Navigate to Settings > Customize > Custom CSS.<br/>
2) Paste in `@import "https://archmonger.github.io/Blackberry-Themes/Extras/bbf_organizr_logout_button.css";` at the **top** of the text box. <br/>