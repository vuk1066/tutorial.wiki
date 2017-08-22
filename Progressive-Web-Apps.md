Source: wikipedia

## Characteristic

* **Progressive** - Work for every user, regardless of browser choice because they’re built with progressive enhancement as a core tenet.
Progressive enhancement is a strategy for web design that emphasizes core webpage content first. This strategy then progressively adds more nuanced and technically rigorous layers of presentation and features on top of the content as the end-user's browser/internet connection allow. 
* **Responsive** - Fit any form factor: desktop, mobile, tablet, or forms yet to emerge.
* **Connectivity independent** - Service workers allow work offline, or on low quality networks.
* **App-like** - Feel like an app to the user with app-style interactions and navigation.
* **Fresh** - Always up-to-date thanks to the service worker update process.
* **Safe** - Served via HTTPS to prevent snooping and ensure content hasn’t been tampered with.
* **Discoverable** - Are identifiable as “applications” thanks to W3C manifests[6] and service worker registration scope allowing search engines to find them.
* **Re-engageable** - Make re-engagement easy through features like push notifications.
* **Installable** - Allow users to “keep” apps they find most useful on their home screen without the hassle of an app store.
* **Linkable** - Easily shared via a URL and do not require complex installation.

## Technologies
* **Manifest** - The web app manifest is a W3C specification defining a JSON-based manifest[6] to provide developers a centralized place to put metadata associated with a web application including:

 1. The name of the web application
 2. Links to the web app icons or image objects
 3. The preferred URL to launch or open the web app
 4. The web app configuration data for a number of characteristics
 5. Declaration for default orientation of the web app
 6. Enables to set the display mode e.g. full screen

* **Service Workers** - They provide a scriptable network proxy in the web browser to manage the web/HTTP requests programmatically. The Service Workers lie between the network and device to supplement the content. They are capable of using the cache mechanisms efficiently and allow error-free behaviour during offline periods.

* **Application** - Shell Architecture -For rapid loading, service workers store the Basic User Interface or "shell" of the RWD web application. This shell provides an initial static frame, a layout or architecture into which content can be loaded progressively as well as dynamically, allowing users to engage with the app despite varying degrees of web connectivity. Technically, the shell is a code bundle stored locally in the browser cache of the mobile device.