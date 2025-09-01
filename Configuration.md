# 1. How can I add a custom API in case the plugin doesn't have one in the default list?
This plugin allows you to create your own API to check for `VPN's`, `Proxy's` and more. To create a custom service, navigate to the `services` folder and create a  `.yml` file where you can paste in the following template.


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

    # 📚 Custom conditions to determine bypass or detection logic.
    # - These conditions allow advanced control based on fields from the
    #   API response.
    #  
    # 📁 Structure:
    # - Each key (e.g. '1', '2', etc.) holds a list of conditions.
    # - Each list works with AND logic (all conditions must match).
    # - Multiple keys result in OR logic (at least one group must match).
    #  
    # 🧩 Syntax:
    # - Use {field} to refer to response fields (e.g. {score}).
    # - Supported operators: '=', '!=', '>', '>=', '<', '<='.
    # - Values can be strings (true/false) or numbers.
    #  
    # 📚 Note: This feature only works in 'JSON' and 'HTML' type,
    # and for make this works in HTML, always use '{foxgate_check}' for
    # use field (only exists this in HTML).
    conditions:
        
        # 💼 Conditions for Bypass
        # - If any group of conditions here matches, the player will be
        #   ignored (not flagged). Use this for trusted connections like mobile
        #   users or low score in risk/fraud.
        #  
        # 📚 Note: Disable this condition with 'bypass: {}'.
        bypass: {
            }
        
        # 🚩 Conditions for Flag.
        # - If any group of conditions here matches, the player will
        #   be flagged (detected). Useful for detecting based on high
        #   risk/fraud score, known abuse, etc.
        #  
        # 📚 Note: Disable this condition with 'bypass: {}'.
        flag: {
            }
```
> [!WARNING]
> 📚 We recommend checking the model the API uses. If its output is in **JSON**, you need to put `JSON` in the `model` field. If its in **HTML**, use `HTML` or if **it's in LIST**, use `CONTAINS` (this is case sensitive).

After creating, you can do `/fg reload` to reload the **configuration file**, **services** and **modules**. To test if it's __works correctly__, check with `/fg verbose` while joining or use `/fg check`, and enable `/fg debug` to view the **output of the API**.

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

    # 📚 Custom conditions to determine bypass or detection logic.
    # - These conditions allow advanced control based on fields from the
    #   API response.
    #  
    # 📁 Structure:
    # - Each key (e.g. '1', '2', etc.) holds a list of conditions.
    # - Each list works with AND logic (all conditions must match).
    # - Multiple keys result in OR logic (at least one group must match).
    #  
    # 🧩 Syntax:
    # - Use {field} to refer to response fields (e.g. {score}).
    # - Supported operators: '=', '!=', '>', '>=', '<', '<='.
    # - Values can be strings (true/false) or numbers.
    #  
    # 📚 Note: This feature only works in 'JSON' and 'HTML' type,
    # and for make this works in HTML, always use '{foxgate_check}' for
    # use field (only exists this in HTML).
    conditions:
        
        # 💼 Conditions for Bypass
        # - If any group of conditions here matches, the player will be
        #   ignored (not flagged). Use this for trusted connections like mobile
        #   users or low score in risk/fraud.
        #  
        # 📚 Note: Disable this condition with 'bypass: {}'.
        bypass: {
            }
        
        # 🚩 Conditions for Flag.
        # - If any group of conditions here matches, the player will
        #   be flagged (detected). Useful for detecting based on high
        #   risk/fraud score, known abuse, etc.
        #  
        # 📚 Note: Disable this condition with 'bypass: {}'.
        flag: {
            }
```

![Example](https://github.com/user-attachments/assets/d2edd8b6-776f-4f3a-8127-59b915321f99)

## 💡 Understanding the debug.
The numbers in the image indicate the following.
1. Is the fields from `fields`, which will search for the 'type' value `(where 'boolean' value will search for 'true'/'false', '0'/'1' or '!0'/'!1' values)`. That message comes from this part:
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
2. The **response from the API**. This will help you in checking what content the API returns which can vary across services. (It's extremely useful when adding an API).
```
[FGP] [DEBUG] Service zowicentral - Response: {"ip":"1.1.1.1","asn":{"asn":13335,"organization":"CLOUDFLARENET"},"malicious":true}
```
3. Fields that were scanned. `values=` are the field's from the **output request** and `fV=` are the values that were found `(from the 'type' field in the configuration)`. If the plugin found the `field` with the `value` required, the plugin will mark it as a VPN/Proxy. **FoxGate** returns if that service was flagged, in this case, `final=true`, means it was flagged.
```
[16:16:22 INFO]: [FGP] [DEBUG] Service zowicentral (values=malicious) (fV=true).
[16:16:22 INFO]: [FGP] [DEBUG] Service zowicentral (final=true)
```

> [!TIP]
> 🔒 See examples in our **list of services** from [**Services - Wiki of FoxGate**](https://github.com/IDCTeam-Group/FoxGate-Issues/wiki/Services) or join [**our discord server to ask questions**](https://discord.idcteam.xyz/).

# 2. How to configure ISP Provider Detection (Lite ASN Module)
> [!WARNING]
> ⚠️ This system **requires a working connection** to **IPInfo** or **Zowi Central**. If the file is missing or cannot be downloaded, ISP checks will stop occuring.

**FoxGate** offers a **Lite version** of `ISP/ASN-based` blocking powered by data from **IPInfo** or **Zowi Central**. This feature lets you allow or deny player connections based on their `Internet Service Provider (ISP)`. This feature uses a periodically downloaded database `(from IPInfo or Zowi Central)` to identify the ISP of an IP address. Based on that data, **FoxGate** can block or bypass detections for specific ISPs.

> [!NOTE]
> 🔒 For a more powerful, accurate, and quick solution, we recommend upgrading to **Premium Edition**, which supports **MaxMind DB**.

## 💼 How to setup it?
1. To enable ISP detection, you first need an **API token from IPInfo**. Create a free account here:

🔗 [IPInfo: Sign Up](https://ipinfo.io/login)

Then go to your dashboard:

🔗 [IPInfo: Dashboard](https://ipinfo.io/dashboard)

Find **the API Token** section and copy your token:

![](https://i.imgur.com/BAES9vB.png)

![](https://i.imgur.com/Thirs99.png)

> [!CAUTION]
> ⚠️ **Note:** The image above does **not** show a token — your real token will appear where the arrow is pointing.

2. Add the Token to Your Config

Go to path 📁 `/plugins/FoxGate/modules/ispfilter.yml`, and paste the copied token into your config file under the `IPInfo` section like so:
```yaml
provider:
    
    #  
    #  🚩 DISABLE
    #     Use this value for disable ISP Module in case
    #     you don't need this feature.
    #  
    #  💼 ZC (Zowi's Central)
    #     Download the database from 'Zowi Central', this
    #     option could be unstable sometimes, for their
    #     web-hosting. The database it's updated every 12
    #     hours automatically.
    #     ⭐ Recommended in case it's first setup or you
    #       reached ratelimit from 'IP-Info'.
    #     🔗 https://central.zowi.gay/
    #  
    #  💼 IPInfo
    #     Download the database from IPInfo, this is
    #     the real provider, which offers stable download
    #     of the database. A key it's required for this.
    #     ⭐ Recommended in case you want stability and
    #       has a key.
    #     🔗 https://ipinfo.io/
    #  
    #  💼 Custom
    #     You can make your own hosting for downloading the
    #     database? Put a custom URL for making it downloading,
    #     but, needs to follow some requeriments.
    #     ⚠ Requeriments:
    #        - Needs to be a '.mmdb' file.
    #        - Needs to be descompressed.
    #        - Needs to follow IPInfo format.
    #        - Needs to return file size in header (avoid issues).
    #        - Needs to be HTTPS always.
    #  
    # If you has questions about this selection, please,
    # join to our discord server.
    # ➡ https://discord.zowi.gay/
    use: ZC
    
    # 🚩 Fallback API in case the primary fails.
    fallback:
    - IPInfo
    
    # Configuration in case it's being using IPInfo.
    # 🔗 https://ipinfo.io/
    ipinfo:
        
        # 🔑 Enter here your key of IPInfo.
        # - Insert your key from IPInfo (https://ipinfo.io/) in case you
        #   don't want to use Zowi's Central for downloading the database.
        #   This option it's extremely recommended.
        #  
        # 💼 GitHub:
        # https://github.com/IDCTeam-Group/FoxGate-Issues/wiki/Configuration#-how-to-setup-it
        key: '{PUT YOUR TOKEN OF IPINFO HERE}'
    
    # Configuration in case you're sure to use one Custom.
    # 📚 Note: Follow the requeriments from the description.
    custom:
        
        # 🔗 Put the URL from were download this database.
        url: ''
```

> [!CAUTION]
> ⚠️ **Alternative:** You can put `ZC` to download the database from [Zowi Central](https://central.zowi.gay/) .
> However, this method uses **Cloudflare R2**, where can has some issues about some countries in case it's denied/blocked `(you can manually whitelist to 'cdn.zowi.gay')`.
> **We strongly recommend using an IPInfo token instead**, use it like **main provider** `(put in 'use' field the value 'IPInfo')` or add it to fallback for load it in case `ZC` it's blocked by your ISP or something goes wrong.

## 🧰 How can I whitelist or blacklist an ISP?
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

Put the **ISP** of an IP in the `list`. For example with the IP `1.1.1.1` (it's `Cloudflare, Inc.`, aka Cloudflare Warp), you can put in:
```yaml
        list:
        - 'Cloudflare, Inc.'
        # - 'Google LLC'
```

If you don't want to whitelist the connections from a **user** or **IP**, you can use the options `blacklist-name` or `blacklist-ip` to prevent certain users or IP's from bypassing getting blocked.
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
Instead of allowing certain ISPs to bypass detection, you can use the **Blocker system** to block or allow players entirely **based on their ISP**, before even checking if their IP is from a VPN/Proxy. This feature works like a **whitelist** `(allow the access to the ISPs listed)` and **blacklist** `(block the access to the ISPs listed)`.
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

The `list` field contains the **ISP** of the IP like with `1.1.1.1` (it's `Cloudflare, Inc.`, aka Cloudflare Warp), so you could add it to the list:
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

If you don't want to blacklist the connections from a **user** or **IP**, you can use the options `whitelist-name` or `whitelist-ip` to stop certain users or IP's from getting blocked.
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

## 🔍 How to find the ISP from an IP?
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
4. Put it in the ISP lists for **Bypass** or **Blacklist**.
