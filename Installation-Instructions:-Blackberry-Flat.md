### Themes for Services _without_ Theme Support<br/>
#### [Plex](https://www.plex.tv/), [Synclounge](https://github.com/samcm/synclounge), [Deluge](https://deluge-torrent.org/), [Jackett](https://github.com/Jackett/Jackett), [Tautulli](https://tautulli.com/), [Filebrowser](https://filebrowser.github.io/)<br/>
For services that don't allow native CSS themes you must use [Nginx](https://nginx.org/en/download.html) to run these services behind a reverse proxy, then edit your configuration to inject CSS. This can be accomplished with subfilter (http_sub_module). Replace the `XXXXX` with the name of the web application you are using. If using the web app within Organizr, we suggest changing `bbf_XXXXX.css` to `bbf_XXXXX_in_organizr.css`.<br/>
```
proxy_set_header Accept-Encoding "";
sub_filter '</head>' '<link rel="stylesheet" type="text/css" href="https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/bbf_XXXXX.css"> </head>';
sub_filter_once on;
```
If you wish to see a sample Nginx server block for reference, [click here](https://github.com/Archmonger/Blackberry-Themes/wiki/Sample-Nginx-Subfilter-Block).

***

### Themes for Services _with_ Native Theme Support<br/>

#### [Ombi](https://github.com/tidusjar/Ombi)<br/>
1) Navigate to Settings > Configuration > Customization > Custom CSS.<br/>
2) Paste in `@import "https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/bbf_ombi.css";`. If using Organizr, change `bbf_ombi.css` to `bbf_ombi_in_organizr.css`.<br/>

_Note: Make sure to have Settings > Configuration > Customization > Preset Themes set to `Please Select` (disabled)._<br/>

#### [Organizr V2](https://github.com/causefx/Organizr)
1) Navigate to Settings > Customize > Custom CSS.<br/>
2) Paste in `@import "https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/bbf_organizr.css";` at the **top** of the text box. Optionally, change `bbf_organizr.css` to `bbf_organizr_minimal_edition.css` depending on stylistic preference.<br/>
3) Navigate to Settings > Customize > Colors and Themes.<br/>
4) Ensure Theme is set to `Organizr` and Style is set to `Dark`.<br/>
5) Navigate to Settings > Customize > Notifications.<br/>
6) Change type to `lzi`.<br/>

**_Optional:_ Suggestions for Better Visual Styling**<br/>
* Enable `Minimal Login Screen` (Settings > Customize > Login Page).<br/>
* Enable `Alternate Homepage Titles` (Settings > Customize > Options).<br/>
* Consider using [BBF Organizr Custom Icons](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions:-Blackberry-Flat#organizr-custom-icons).

***

### Extras<br/>

#### [Organizr Minimal Edition Tooltips](https://github.com/Archmonger/Blackberry-Themes/blob/master/Extras/bbf_organizr_minimal_edition_tooltips.js)<br/>
_Note: By default, BBF Organizr Minimal Edition automatically prevents the sidenav from expanding on hover. In order to see tab names, it is recommended you follow these steps._
1) Navigate to Settings > Customize > Custom Javascript.
2) Paste in `$.getScript('https://archmonger.github.io/Blackberry-Themes/Extras/bbf_organizr_minimal_edition_tooltips.js');`.

#### [Organizr](https://github.com/causefx/Organizr) [Custom Icons](https://github.com/Archmonger/Blackberry-Themes/tree/master/Icons)<br/>
1) Navigate to Settings > Tab Editor > Tabs.<br/>
2) On each individual tab, click `Edit`.<br/>
3) For `Tab Image`, paste in `https://archmonger.github.io/Blackberry-Themes/Themes/Blackberry-Flat/Icons/bbf_XXXXX.png`. Replace the `XXXXX` with the name of the icon you are using, which can be found by looking through the [Icons](https://github.com/Archmonger/Blackberry-Themes/tree/master/Themes/Blackberry-Flat/Icons) folder. A preview image containing all icons is available within this repository's [Screenshots](https://github.com/Archmonger/Blackberry-Themes/blob/master/Screenshots) folder.<br/>

#### [Organizr Stylized Icon for Sidenav Logout Button](https://github.com/Archmonger/Blackberry-Themes/blob/master/Extras/bbf_organizr_logout_button.css)<br/>
_Note: By default, BBF Organizr Minimal Edition automatically deletes the sidenav logout button. This is due to the fact that a logout button is already present in the user dropdown menu. However, the sidenav logout button will be automatically re-enabled when following the instructions below._<br/>
1) Navigate to Settings > Customize > Custom CSS.<br/>
2) Paste in `@import "https://archmonger.github.io/Blackberry-Themes/Extras/bbf_organizr_logout_button.css";` at the **top** of the text box. <br/>

***

### Suggested Organizr Configuration<br/>
* **Organizr V2:** Depending on stylistic preference, use [BBF Organizr Minimal Edition](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions:-Blackberry-Flat#organizr-v2). Ensure that Plex Back-end authentication is turned on, and do not use Plex oAuth due to stylistic purposes and ease of use (Settings > System Settings > Main > Authentication > Authentication Backend). Disable Organizr local user registration (Settings > System Settings > Main > Login > Hide Registration) and have all users login through their Plex credentials. Have PHP Mailer's Forgot Password function to provide a link to Plex's [password reset page](https://app.plex.tv/auth#?resetPassword) (Settings > Plugins > PHP Mailer > Templates > Reset Password). Have no tabs to be set up as "Splash" (Settings > Tab Editor > Tabs) since the splash screen is unneeded. Use Minimal Edition Tooltips.<br/>
* **Plex:** Use [BBF Plex in Organizr](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions:-Blackberry-Flat#non-integrated-themes). We suggest making this the first Organizr tab, and naming it "Watch". We also suggest setting it to be the default tab. Have this tab be user viewable.<br/>
* **Ombi:** Use [BBF Ombi in Organizr](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions:-Blackberry-Flat#ombi). We suggest making this the second Organizr tab and naming it "Request". Have this tab be user viewable and configured with Organizr SSO.<br/>
* **Synclounge:** Use [BBF Synclounge in Organizr](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions:-Blackberry-Flat#non-integrated-themes). We suggest making this the third Organizr tab and naming it "Requests". Have this tab be user viewable.<br/>
* **Tautulli:** Use [BBF Tautulli in Organizr](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions:-Blackberry-Flat#non-integrated-themes). We suggest making this the fourth Organizr tab and naming it "Statistics". Have this tab be user viewable, set up Guest Access within Tautulli and configured with Organizr SSO.<br/>
* **Organzr Homepage:** Utilize the Organizr homepage as a dedicated calendar tab with Plex Now Playing underneath the calendar (Settings > Tab Editor > Homepage Items). We suggest making this the fifth Organizr tab. Have this tab be user viewable. If you consider adding more elements to the homepage, consider making them only viewable by Co-Admins or Admins. This is to avoid having "Recently Added" on both the Plex tab and Organizr Homepage tab, and requested information on both the Ombi tab and Organizr Homepage tab. It's generally good design to avoid presenting redundant information to users. 
* **Donate:** Use [BBF Organizr Custom Icons](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions:-Blackberry-Flat#organizr-custom-icons) to choose a donation button (Bitcoin/Paypal/Donate/Donate_Alternate). Set Organizr to open your donation link in a new window. We suggest making this the sixth Organizr tab. Have this tab be user viewable.
* **Jackett:** Use [BBF Jackett in Organizr](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions:-Blackberry-Flat#non-integrated-themes). Have this tab be viewable by ADMINS ONLY.<br/>
* **Deluge:** Use [BBF Deluge in Organizr](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions:-Blackberry-Flat#non-integrated-themes). Have this tab be viewable by ADMINS ONLY.<br/>
* **Filebrowser:** Use [BBF Filebrowser in Organizr](https://github.com/Archmonger/Blackberry-Themes/wiki/Installation-Instructions:-Blackberry-Flat#filebrowser). Have this tab be viewable by ADMINS ONLY.<br/>
*  **Sonarr:** Coming soon.<br/>
*  **Radarr:** Coming soon.<br/>