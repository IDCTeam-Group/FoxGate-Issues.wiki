# 1. How can I add a custom API in case the plugin doesn't has in default list?
The plugin allows to the people creating their own API for checking `VPN`, `Proxy` and more. To create a custom service, it's too easy, you need to enter to the folder `services` and create a file `.yml`, which you need to enter the template.


## 💼 Template for creating a new service.
```yaml
#  __                 _              
# / _\ ___ _ ____   _(_) ___ ___ ___ 
# \ \ / _ | '__\ \ / | |/ __/ _ / __|
# _\ |  __| |   \ V /| | (_|  __\__ \
# \__/\___|_|    \_/ |_|\___\___|___/
#  
# The configuration is generated with our File Manager,
# which overrides the real comments. See the description of
# every available services in our GitHub repository of
# issues and wiki.
#  
# 💼 GitHub:
# https://github.com/IDCTeam-Group/FoxGate-Issues/wiki/Services
#  
# 📚 Note: Use 'Ctrl+F' to search the service, and put the file
# name for search more easy. ^^

# 🔩 Enable this service?
enabled: true
# 🔑 Add this field in case require key.
# - This is used for '{KEY}' variable in the
#   headers or URL fields.
key: ''

# 📚 Model of the response.
# - Add the model to handle the response of
#   the API. Check the response type and set one
#   correctly for making this works properly.
#  
# 📁 Supported values:
# - HTML
# - JSON
# - CONTAINS
model: JSON
# 🔗 URL of the API.
# - This field is important, insert the URL of
#   the service for response.
#  
# 📁 Supported placeholders:
# - {IP} - Return the player's IP.
# - {KEY} - Return 'key' field value.
url: https://myantivpn.com/check/{IP}
# ⛓ Headers to use.
# - Set custom headers in case it's required.
#   The values can be in List or Map.
#  
# 📚 Note: Set to '[]' or '{}' to disable.
headers: {
    }

# 💡 Values to check.
values:
    
    # 🧩 Fields to check.
    # - Disable the fields to check with using
    #   the value '{}'. If you exclude this value,
    #   field 'type' will check if the final
    #   response contains that value.
    fields:
    - VPN
    # 🚩 Type to determine.
    # - Determine which value needs to determine
    #   if the connection it's a VPN/Proxy or another,
    #   this will check for a String.
    #  
    # 📚 Note: Use 'boolean' for check for any boolean
    # boolean, like: 'true'/'false' or '0'/'1'.
    type: boolean
```
> [!WARNING]
> 📚 We recommend check the model which the API uses, if their output it's **JSON**, you need to use in `model` field: `JSON`, in case it's only a **HTML**, use `HTML` or if **it's in LIST**, use `CONTAINS` (this follow case sensetive).

After creating, you can do `/fg reload` to reload the **configuration file**, **services** and **modules**. Test if this __works correctly__, check if this works with `/fg verbose` while joining or using `/fg check`, and enable `/fg debug` for view the **output of the API**.

## 📁 Example with 'Zowi Central'.
```yaml
# 🔩 Enable this service?
enabled: true
# 🔑 Add this field in case require key.
# - This is used for '{KEY}' variable in the
#   headers or URL fields.
key: ''

# 📚 Model of the response.
# - Add the model to handle the response of
#   the API. Check the response type and set one
#   correctly for making this works properly.
#  
# 📁 Supported values:
# - HTML
# - JSON
# - CONTAINS
model: JSON
# 🔗 URL of the API.
# - This field is important, insert the URL of
#   the service for response.
#  
# 📁 Supported placeholders:
# - {IP} - Return the player's IP.
# - {KEY} - Return 'key' field value.
url: https://central.zowi.gay/check/{IP}
# ⛓ Headers to use.
# - Set custom headers in case it's required.
#   The values can be in List or Map.
#  
# 📚 Note: Set to '[]' or '{}' to disable.
headers: {
    }

# 💡 Values to check.
values:
    
    # 🧩 Fields to check.
    # - Disable the fields to check with using
    #   the value '{}'. If you exclude this value,
    #   field 'type' will check if the final
    #   response contains that value.
    fields:
    - malicious
    # 🚩 Type to determine.
    # - Determine which value needs to determine
    #   if the connection it's a VPN/Proxy or another,
    #   this will check for a String.
    #  
    # 📚 Note: Use 'boolean' for check for any boolean
    # boolean, like: 'true'/'false' or '0'/'1'.
    type: boolean
```

![Example](https://github.com/user-attachments/assets/d2edd8b6-776f-4f3a-8127-59b915321f99)

## 💡 How to understand the debug.
From the message from above, we leaved some numbers for indicate which says every message from it.
1. Are the fields from `fields`, which will search for the 'type' value `(where 'boolean' value will search for 'true'/'false', '0'/'1' or '!0'/'!1' values)`. That message comes from this part:
```yaml
# 💡 Values to check.
values:
    
    # 🧩 Fields to check.
    # - Disable the fields to check with using
    #   the value '{}'. If you exclude this value,
    #   field 'type' will check if the final
    #   response contains that value.
    fields:
    - malicious
    # 🚩 Type to determine.
    # - Determine which value needs to determine
    #   if the connection it's a VPN/Proxy or another,
    #   this will check for a String.
    #  
    # 📚 Note: Use 'boolean' for check for any boolean
    # boolean, like: 'true'/'false' or '0'/'1'.
    type: boolean
```
2. The second message output the **response of the API**. This will help you in check what content **return the API**, so you can view transparency of that **requested service** (it's extremely useful in case you're adding an API).
```
[FGP] [DEBUG] Service zowicentral - Response: {"ip":"1.1.1.1","asn":{"asn":13335,"organization":"CLOUDFLARENET"},"malicious":true}
```
3. Says the fields where it's **Scanned**, in this message, `values=` are the field's from the **output request** and `fV=` are the value founded `(from the 'type' field in the configuration)`. If the plugin found the `field` with the `value` required, the plugin will mark this has VPN/Proxy. And, the final, **FoxGate** returns if in that service was flagged, in this case, `final=true`, means was flagged.
```
[16:16:22 INFO]: [FGP] [DEBUG] Service zowicentral (values=malicious) (fV=true).
[16:16:22 INFO]: [FGP] [DEBUG] Service zowicentral (final=true)
```

> [!TIP]
> 🔒 See examples in our **list of services** from [**Services - Wiki of FoxGate**](https://github.com/IDCTeam-Group/FoxGate-Issues/wiki/Services) in case it's necessary or join to [**our discord server for ask questions**](https://discord.idcteam.xyz/).

# 2. How to configure the module ISP Provider Detection (Lite ASN Module)
> [!WARNING]
> ⚠️ This system **requires a working connection** to **IPInfo** or **Zowi Central**. If the file is missing or cannot be downloaded, ISP checks will stop functioning.

**FoxGate** offers a **Lite version** of `ISP/ASN-based` blocking powered by data from **IPInfo** or **Zowi Central**. This feature lets you allow or deny player connections based on their `Internet Service Provider (ISP)`. This feature uses a periodically downloaded database `(from IPInfo or Zowi Central)` to identify the ISP of an IP address. Based on that data, **FoxGate** can block or bypass detections for specific ISPs.

> [!NOTE]
> 🔒 For a more powerful, accurate, and faster solution, we recommend upgrading to our **Premium Edition**, which supports **MaxMind DB**.

## 💼 How to setup it?
1. To enable ISP detection, you first need an **API token from IPInfo**. Create a free account here:

🔗 [IPInfo: Sign Up](https://ipinfo.io/login)

Then go to your dashboard:

🔗 [IPInfo: Dashboard](https://ipinfo.io/dashboard)

Find **the API Token** section and copy your token:

![](https://i.imgur.com/BAES9vB.png)

![](https://i.imgur.com/Thirs99.png)

> [!CAUTION]
> ⚠️ **Note:** The image above does **not** show my token — your real token will appear where the arrow is pointing.

2. Add the Token to Your Configuration
Paste the copied token into your configuration file under the `isp` section like so:
```yaml
   # ISP Provider Detection
   # - Limit connections and/or allow bypass if a player is using
   #   an allowed or disallowed ISP.
   #   This feature works by downloading a file from Zowi Central/IPInfo
   #   containing a list of ISPs based on their IP addresses.
   #
   # (!) This only works if the file is successfully downloaded from
   #     Zowi Central/IPInfo. If the site goes down and the file is deleted
   #     locally, the feature will stop working.
   #     We always strive to keep the service stable and online.
   #
   # REMEMBER! This is a Lite "ASN" module, you could purchase our
   # Premium Edition for a complete and perfect alternative of this.
   # The complete module, works with MaxMind DB, which works faster,
   # more optimized, complete list of IP's, extensive support, etc.
   isp:
     # You want to download in Zowi's Central the database
     # files? If you has enabled this, this will be downloading
     # in Zowi's Central instead of IPInfo. (this update every
     # 12 hours and has ratelimit of 10 downloads per 10
     # minutes)
     #
     # (!) This could be unstable, it's only recommended
     #     use this option in case you need fast, first
     #     startup or you already received ratelimit in
     #     IPInfo.
     zowi_database: false
     
     # Enter here your key of IPInfo for enabling this
     # feature, if you leave this empty, this disable
     # this feature. This is used to download
     # the database.
     #
     # Get a key from: https://ipinfo.io/login
     key: "{PUT YOUR TOKEN HERE}"
```

> [!CAUTION]
> ⚠️ **Alternative:** You can enable `zowi_database: true` to download the database from [Zowi Central](https://central.zowi.gay/).
> However, this method may be unstable and slower on certain hostings.
> **We strongly recommend using your IPInfo token instead.**

## 🧰 How can I make a ISP get whitelisted or blacklisted?
You can whitelist (bypass) or blacklist a specific **Internet Service Provider** (ISP) based on its name or IP address.

### ➡ Bypass
Allow specific ISPs to bypass VPN detections by adding them to the list:
```yaml
     # Bypass detections of FoxGate.
     bypass:
        # Add the list of ISP name allowed for bypass detections
        # of VPN in FoxGate. Use the value "[]" to disable, like:
        #
        # list: []
        list: []
        # - 'Cloudflare, Inc.'
        # - 'Google LLC'
        # Blacklist the bypass to this name's.
        # Works like the configuration of the antivpn system.
        blacklist-name:
          - 'ImZowi' # It's me! :3
        # Blacklist the bypass to this IP's.
        # Works like the configuration of the antivpn system.
        blacklist-ip:
          - '127.0.0.1'
```

When you get their ISP, you need to put in the `list` field their name, example, you get the **ISP** of the IP `1.1.1.1` (it's `Cloudflare, Inc.`, aka Cloudflare Warp), you can put in, like:
```yaml
        list:
        - 'Cloudflare, Inc.'
        # - 'Google LLC'
```

But, in case you don't want whitelist connections from an **user** or **IP**, you can use the option `blacklist-name` for prevent the bypass in certain user or `blacklist-ip` for certain IP's.
```yaml
        # Blacklist the bypass to this name's.
        # Works like the configuration of the antivpn system.
        blacklist-name:
          - 'ImZowi'
          - 'ImLowiii'
          - 'SirSpaceness'
          - '...'
        # Blacklist the bypass to this IP's.
        # Works like the configuration of the antivpn system.
        blacklist-ip:
          - '127.0.0.1'
          - '1.0.0.1'
          - '...'
```

### ➡ Blocker
Instead of allowing certain ISPs to bypass detection, you can use the **Blocker system** to block or allow players entirely **based on their ISP**, before even checking for VPN/Proxy. This feature works like **whitelist** `(allow the access to the ISPs listed)` and **blacklist** `(block the access to the ISPs listed)`.
```yaml
     # Whitelist/blacklist connections from X ISPs.
     # The player is blocked from joining but the IP doesn't get verified!
     blocker:
        # Define the type of usage to this list.
        # 'whitelist': Allow the access to certain ISPs.
        # 'blacklist': Deny the access in certain ISPs.
        type: 'blacklist'
        # Add the list of ISP names for block/allow connections
        # to the server. Use the value "[]" to disable, like:
        #
        # list: []
        list:
        - 'InMotion Hosting, Inc.'
        - 'root SA'
        - 'Datacamp Limited'
        - 'M247 Europe SRL'
        - 'Sentris Network LLC'
        - 'Total Server Solutions L.L.C.'
        - 'Performive LLC'
        - 'Todas LAS Redes SA'
        - 'Hostingforex S.A'
        - 'LeaseWeb Netherlands B.V.'
        - 'EGIHosting'
        - 'IP- Accelerated IT Services GmbH'
        # Add the connections to the database for prevent joining
        # in X amount of type? This is useful if you want deny
        # connections of bots in certain countries.
        #
        # "The player is blocked from joining but the IP doesn't get verified!"
        # In this case, the plugin add the player to the database like
        # "Blocked", but doesn't save services detected, because the player
        # isn't scanned for VPN/Proxy.
        database:
            # Enable this feature?
            enable: true
            # Determine here the time to add the player to
            # the database in case their ISP isn't allowed to
            # join in hours.
            time: 2
        # Message to return when a player isn't from a ISP that isn't allowed
        # to join, this is useful for kick the player fast without commands. You can
        # use the placeholders: %PLAYER%, %IP%, %UUID% and %ISP%.
        kick: "<red>You have been disconnected by FoxGate:\n<white>Your ISP isn't allowed from joining! (%ISP%)\n\n<gray>This is an error? <white>Join to our discord server.\n<aqua><underlined>discord.idcteam.xyz"
        # Notification when a player is kicked. You can suppress this with only
        # leave in blank.
        notify: '{prefix} <aqua>{player} <gray>has been removed for joining in blacklisted ISP: <aqua>{ISP}</aqua>! <green>({IP})'
        # Whitelist the detection to this name's.
        # Works like the configuration of the antivpn system.
        whitelist-name:
          - 'ImZowi' # It's me! :3
        # Whitelist the detection to this IP's.
        # Works like the configuration of the antivpn system.
        whitelist-ip:
          - '127.0.0.1'
        # Actions to make when is detected.
        # - Use this to kick with the plugin instantly:
        #
        # - 'kick'
        #
        #   Or add your custom command. Disable this feature
        #   with only adding 'actions: {}'.
        actions:
          - 'kick'
        # Change here the status name in the command '/foxgate status'
        # to show when a player is detected in the database has been blocked
        # for their ISP. This is in the case, the player was blocked
        # for the option 'database' enabled.
        status: '<gold>Blocked by their ISP.'
```

When you get their ISP, you need to put in the `list` field their name, example, you get the **ISP** of the IP `1.1.1.1` (it's `Cloudflare, Inc.`, aka Cloudflare Warp), you can put in, like:
```yaml
        list:
        - 'InMotion Hosting, Inc.'
        - 'root SA'
        - 'Datacamp Limited'
        - 'M247 Europe SRL'
        - 'Sentris Network LLC'
        - 'Total Server Solutions L.L.C.'
        - 'Performive LLC'
        - 'Todas LAS Redes SA'
        - 'Hostingforex S.A'
        - 'LeaseWeb Netherlands B.V.'
        - 'EGIHosting'
        - 'IP- Accelerated IT Services GmbH'
        - 'Cloudflare, Inc.'
```

But, in case you don't want blacklist connections from an **user** or **IP**, you can use the option `whitelist-name` for prevent the block in certain user or `whitelist-ip` for certain IP's.
```yaml
        # Whitelist the detection to this name's.
        # Works like the configuration of the antivpn system.
        whitelist-name:
          - 'ImZowi'
          - 'ImLowiii'
          - 'SirSpaceness'
          - '...'
        # Whitelist the detection to this IP's.
        # Works like the configuration of the antivpn system.
        whitelist-ip:
          - '127.0.0.1'
          - '1.0.0.1'
          - '...'
```

## 🔍 How to find their ISP?
To find the ISP of a given IP:

1. Visit: `https://ipinfo.io/{IP}` - Example: `https://ipinfo.io/1.1.1.1`
2. Look for the `"ASN"` field. Example:
```
ASN: AS13335 - Cloudflare, Inc.
```
3. Take the part **after the dash** — in this case:
```
Cloudflare, Inc.
```
4. Put in the list for **Bypass** or **Blacklist** for their ISP.
