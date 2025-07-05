# 🔑 Permissions
- **foxav.notifications** - See the notify message when a user is detected with **VPN**.
- **foxav.command** - Permission used to use any commands of **FoxGate**.
- **foxav.bypass** - Permission used to bypass the detection of **FoxGate**.

# 🌴 Commands
- **/foxgate <add/remove> <name/IP> [allow/deny]:** Add or remove a IP from the database, this is used to restringe access and don't make request for certain hours.
- **/foxgate check <name/IP>:** Check an IP for **VPN**/**Proxy**.
- **/foxgate clearcache:** Clear the list of cache if you needs.
- **/foxgate db <purge/reconnect>:** Reconnect the database or purge the information of the database.
- **/foxgate debug:** Enable the messages of debug for checking what are the plugin doing.
- **/foxgate reload:** Reload the **configuration file**, **services** and **modules**.
- **/foxgate status <name/IP>:** View information from an **IP registered in the database**.
- **/foxgate verbose:** Enable/disable the verbose output.
- **/foxgate whitelist <add/remove/info/purge> [name/ip] [reason] [time]:** Add, remove, purge or view information from **an user in the white-list**, useful for **allow users from bypass the AntiVPN detection and some modules**.