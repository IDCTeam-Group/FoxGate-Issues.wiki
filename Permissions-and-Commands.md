# 🔑 Permissions
- **foxav.notifications** - See the notify message when a user is detected with **VPN**.
- **foxav.command** - Permission used to use any commands of **FoxGate**.
- **foxav.bypass** - Permission used to bypass the detection of **FoxGate**.

# 🌴 Commands
- **/foxgate <add/remove> <IP> [allow/deny]:** Add or remove a IP from the database, this is used to restringe access and don't make request for certain hours.
- **/foxgate verbose:** Enable/Disable the verbose output.
- **/foxgate reload:** Reload the configuration file.
- **/foxgate db <purge/reconnect>:** Reconnect the database or purge the information of the database.
- **/foxgate status <ip>:** View information from an IP registered in the database.