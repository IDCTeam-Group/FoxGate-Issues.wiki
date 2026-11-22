# 👑 Why FoxGate+ has been created?
**FoxGate** was created to compete with others **AntiVPN** plugins. The goal was to develop an anti-VPN solution that is **faster**, **highly customizable**, and **compatible** with a wide range of servers, versions, and software. The [**free version of FoxGate**](https://modrinth.com/plugin/foxgate) already includes **numerous features essential for most servers**. However, some users want additional functionalities, such as **Discord Webhook** integration and **other advanced options**. To meet these demands, a **Plus** version was developed, maintaining the optimized core functionalities while introducing essential new features.
<br/>
<br/>
* [BuiltByBit](https://builtbybit.com/resources/61530)
* [voxel.shop](https://polymart.org/resource/7327/) (unsupported, customers can migrate to other platforms)
* [SpigotMC](https://www.spigotmc.org/resources/123563/)
* [Leaf Delta](https://leafdelta.com/market/ImZowi/plugins/foxgate)
* [MC-Foundry](https://mc-foundry.com/p/foxgate-antivpn)
<br/>

# 🪄 Features.

<p align="center"><h2>1️⃣ Discord Webhook: Notifications through Discord.​</h2></p>

Instantly _sends alerts or messages_ to **Discord** when a player attempts to join using a **VPN**, **proxy**, or has been blocked due to their **country**, **ASN**, **ISPFilter module** or **IPRange module**. This feature ensures that server staff can stay informed in real time while provides information about the connection in case it's possible.​
​\
\
➡️ Documentation by Discord: [support.discord.com](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks)​
<br/>
<p align="center"><img width="75%" height="75%" alt="image" src="https://github.com/user-attachments/assets/8ad34d8a-3f19-4b31-8580-6a64f5d6ee6e" /></p>

***

<p align="center"><h2>2️⃣ GeoLocation Module: Countries and ASNs.​​</h2></p>

Enable the **detection for GeoLocation** when a player join to the server. If this feature is enabled, this allow the ability to **block** or **whitelist** country/ASN from **joining** or **detecting**. This works using a local database (means, you doesn't require to use an API for obtaining the data of both), that the plugin downloads automatically in your preference. The plugin supports the databases from: **MaxMind** (default), **IPInfo** and **IPLocate**.​
​\
\
➡️ Documentation by Cloudflare about "_What it's an ASN?_": [cloudflare.com](https://www.cloudflare.com/learning/network-layer/what-is-an-autonomous-system/)​
<br/>

Also, this feature works with our **known ASN list**, where the plugin install a list from our **cloud** with a large list of **blocked ASNs** that helps in prevent **VPNs**, **Proxies** and **Tors**. This list updates constantly and download automatically for you every X time of hours, and help in detect while your server has ratelimit in services, because this works in **local checking**. Warning! This requires having the module of **GeoLocation**.​
<br/>
```yaml
# ✨ Download known malicious ASN's list.
# - Uses Zowi's Central for download a list of known
#   malicious ASN's for blocking, available only for
#   buyers and original plugin.
#
# 📚 Note: You can report for add a malicious or removing
# a false flagged ASN. Some ISP's blocked in this
# feature, are for bad reputation or for providing
# hosting/VPN.
known:

    # 🚩 Enable this feature?
    enable: true
    # ⌛ Time (in hours) to scanning for downloading new
    # information about known ASN's list.
    # - Buyers can help in report known malicious ASN's and
    #   save in a list, which everyone with Plus Edition can
    #   download and prevent more VPN's, Bot's, and others stuff.
    #
    #   ➡ Use 'DISABLE' for disable the update.
    time: '2'
    # 🌎 Include all suspecious ISPs?
    # - This option will includes some suspecious ISPs for
    #   VPNs, Tor, Proxies and others, useful for making strict
    #   detections but can make false flags. This feature
    #   works with 'excluded' option.
    #
    # 📚 Note: Ask to our discord server for the list in case
    # you want only block specifies.
    suspecious_isps: false

    # 🧰 External provider.
    # - Use this option in case you want use another external
    #   list of ASNs. The plugin tries to handle it and update
    #   it.
    #   ⚠ Requeriments:
    #     - Needs to be a JSON(5) format.
    #     - Needs to be HTTPS always.
    #     - Needs to return file size in header (avoid issues, If isn't raw).
    #     - Needs to return status 200.
    #     - Needs to be a dowloadable file in output (If isn't raw).
    #     - Needs to be a array-json format only.
    #
    # 📚 Note: Supports JSON5, but requires to be a JSON format,
    # without a JSON5 feature (plugin uses Gson for load and cache).
    # ➡ https://discord.zowi.gay/
    provider:

        # 📁 Enable this feature?
        # - This feature will break options like 'suspeciois_isps'
        #   and in case you bought Extended ASN List, this doesn't
        #   will be applied. All options mentioned before, are only
        #   available in the original provider, using another provider
        #   only will be used their content of ASN List.
        #
        # ⚠ Warning: FoxGate will try to remove important data from the
        # headers while using this option for prevent malicious actors,
        # it's always recommended use original provider. USE THIS AT YOUR
        # RISK WHILE USING THIS IN UNTRUSTED SOURCES!
        enabled: false
        # 🔗 URL to get the downloadable/raw file.
        # - Follow all requeriments attached above first
        #   for enabling provider. Leaving this empty will
        #   make the feature non-functional.
        url: ''

    # 💼 Exclude ASN's from the known list in case one
    # give's false flags to you.
    #
    # 📚 Note: You can request for removing in case it's
    # a false flag.
    excluded: []
```
> [!NOTE]
> ### ❝ What it's the extended list?
> The **Extended List** (an addon), it's an improved version of the list that blocks more **ASNs** in our **known ASN list** (the **Normal** already it's the default when you bought the **Plus Edition**). The purpose of this list, it's block and protection you from small to medium providers of VPN and others probably "unknown" in AntiVPN services or plugins.​

<p align="center">
<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/0ee34642-3e15-440e-a228-6010ed8025fa" /><img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/a2fac47c-4c3d-45d5-856f-d8131a6fccd4" />
</p>

***

<p align="center"><h2>3️⃣ Telegram Forward: Notifications through Telegram.​​</h2></p>

Instantly _sends alerts or messages_ to **Telegram** when a player attempts to join using a **VPN**, **Proxy**, or has been blocked due to their **Country**, **ASN**, **ISPFilter module** or **IPRange module**. You can use this feature to send to a **user**, **group** or **supergroup (threads supported)** using a **bot of Telegram**. You can follow the instructions made by **Telegram** or contact to our discord server for help.​
​\
\
➡️ Documentation by Telegram: [core.telegram.org](https://core.telegram.org/bots#how-do-i-create-a-bot)​
<br/>
<p align="center"><img width="75%" height="75%" alt="image" src="https://github.com/user-attachments/assets/45ada73e-bb1f-4b2a-abae-b3506a0b1ce9" /></p>

***

<p align="center"><h2>4️⃣ Restricted Servers: Block access to subservers in specify.​​​</h2></p>

Limit _which subservers from your proxy, blocked users_ can **join or not**. Useful if you want to block users **but let it join to certain servers or just to the lobby**/**hub**. This feature **works only in supported proxies instances** (including their forks), like: **BungeeCord**, **Velocity** and **WaterdogPE**.​
To make this works, requires some requeriments.​
<br />
<br />
```yaml
#    __          _        _      _           _
#   /__\ ___ ___| |_ _ __(_) ___| |_ ___  __| |
#  / \/// _ / __| __| '__| |/ __| __/ _ \/ _` |
# / _  |  __\__ | |_| |  | | (__| ||  __| (_| |
# \__\_/\___|___/\__|_|  |_|\___|\__\___|\__,_|
# / _\ ___ _ ____   _____ _ __ ___
# \ \ / _ | '__\ \ / / _ | '__/ __|
# _\ |  __| |   \ V |  __| |  \__ \
# \__/\___|_|    \_/ \___|_|  |___/
#
# Limit which subservers from your proxy, blocked users can
# join or not.
# When a player get detected but this feature it's enabled,
# the player can log-in correctly without getting denied,
# allowing the connection to certains subservers/backends in
# your Proxy. This is useful in case you want players can
# join to your hub but no in games-mode.
#
#    🚩 This is feature it's available only for:
#    ➡ BungeeCord
#    ➡ Velocity
#    ➡ WaterdogPE
#
# 📚 Note: If you enable this feature but the server isn't
# in the list, the player probably can join without getting
# denined in certain scenaries.
# 🚩 Warning! This feature requires option 'scanner.block.cache'
# from 'config.yml' enabled. Why? We aiming in reducing
# database calls to prevent bot-attacks and saving performance,
# this it's a better way.
#
# ❓ Has questions? Join to the discord server:
# - https://discord.zowi.gay/
# - https://discord.idcteam.xyz/

# 📁 Enable this feature?
enable: false

# 🧰 Define the type of usage to this list.
# - 'whitelist': Allow the access to certain servers.
# - 'blacklist': Deny the access in certain servers.
type: whitelist
# 📍 Add the list of servers names for block/allow connections.
# - Uses RegEx if you needs. The list of under, only was
#   examples using RegEx, you can change with your servers
#   names (the name used for connect the proxy to backends).
#
# 📚 Note: If you leave whitelist/blacklist type and this is
# empty, will disable the feature.
list:
- auth.*
- lobby.*
```

***

<p align="center"><h2>5️⃣ VK Forward: Notifications through VK (New Module).​​​</h2></p>

Instantly _sends alerts or messages_ to **Telegram** when a player attempts to join using a **VPN**, **Proxy**, or has been blocked due to their **Country**, **ASN**, **ISPFilter module** or **IPRange module**. You can use this feature to send to a **group chat**/**community** or **another** using **access tokens**.​
​\
\
➡️ Documentation by **VK**: [dev.vk.com](https://dev.vk.com/en/api/access-token/community-token/in-community-settings)​
<br/>
<p align="center"><img width="75%" height="75%" alt="image" src="https://github.com/user-attachments/assets/ee5ca368-d25b-43ef-b544-06e7ad7c9a08" /></p>

***

# 🪴 Addons.
> [!WARNING]
> The **addons** works using our **DRM system**, when you bought it while using **Plus Edition** version of FoxGate, it's required to contact me in the [discord server](https://discord.com/invite/FTtVXfj) `(user: @imfoxer)`. You can bought these **addons** through **BuiltByBit** (if you bought the plugin on it) or [**Ko-Fi**](https://ko-fi.zowi.gay/) (contact me in discord after bought).
<br />

> <p align="center"><h2>Extended ASN List​​​</h2></p>

The plugin has a private list for customers which it's **known ASN List**, where has the objective of **detect VPNs and Tors providers** before reaching to services detection. This it's useful for prevent **certain amount of bot attacks that uses Tor or VPN providers** for joining to the server. The price it's `$4.99 USD`.

***

> <p align="center"><h2>Residential Proxies​​​</h2></p>

My **backend API** and the **plugin .jar** contains check for **Residential Proxies**. When you bought this addon, your license will receive the ability to download residential proxies list (catched from my backend using real providers like **Proxy-Seller**, **711Proxy**, **IPRoyal** and **Proxies.Fo**) for block with more accurate certain bot-attack and VPN/proxies providers. **THIS FEATURE REQUIRES MAINTAIN "IPRANGE" MODULE AND SOMETIMES CAN HAPPENS BYPASS, THIS MODULE JUST CAN DETECT THE CATCHED IPS BY THE BACKEND, NOT ALL**. The price it's `$1.99 USD`.

> [!NOTE]
> You can use the same key of the **DRM system** and this addon for use in our **API** for detect **residential proxies**. Take a see our API: https://api.zowi.gay/ip `?key={key}`.