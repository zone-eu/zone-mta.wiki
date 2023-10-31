# ZoneMTA plugins

If you create a ZoneMTA app using the command line tool, then you should have a folder called "plugins" in the application directory. This is where you can put your custom plugins that can be included in the main process. To enable a plugin, edit "plugins" section in the application configuration and add the plugin information to it. Plugin locations are resolved relative to the application plugins folder, so using "./my-plugin" would point to "path/to/app/plugins/my-plugin". The exception is core plugins (starts with "core/"), which resolve to the core plugins folder in ZoneMTA source and plugins installed from npm (start with "module/").

## Installable plugins

Here are some plugins that you can install from npm:

* [zonemta-delivery-counters](https://github.com/andris9/zonemta-delivery-counters) – needed by [ZMTA-WebAdmin](https://github.com/zone-eu/zmta-webadmin), counts sent and bounced messages
* [zonemta-loop-breaker](https://github.com/andris9/zonemta-loop-breaker) – helps to detect and break mail loops, ensures that the same message is not sent to the same recipient more than once by adding a tracking header
* [zonemta-multi-dkim](https://github.com/Mindbaz/zonemta-multi-dkim) - Load & use a dkim key file based on a header value
* [zonemta-auth-keycloak](https://github.com/Mindbaz/zonemta-auth-keycloak) - Authentication with Keycloak
* [zonemta-auth-keycloak-token](https://github.com/Mindbaz/zonemta-auth-keycloak-token)  - Authentication with Keycloak token
* [zonemta-block-zone](https://github.com/Mindbaz/zonemta-block-zone) - Block sending to specific zone(s)
* [zonemta-dry-run](https://github.com/Mindbaz/zonemta-dry-run) - change zonemta mail receiver for testing purpose (With that you can reroute emails to your proper mail server)
* [zonemta-auth-boundary](https://github.com/Mindbaz/zonemta-auth-boundary) - Authentication with Boundary (Hashicorp)