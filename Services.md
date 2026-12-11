This it's an alternative page to view all real comments for our default services. Do you want create your custom service or add one that doesn't exists? [Click here to see the tutorial, it's extremely easy implement one](https://github.com/IDCTeam-Group/FoxGate-Issues/wiki/Configuration#1-how-can-i-add-a-custom-api-in-case-the-plugin-doesnt-have-one-in-the-default-list)!

# ⭐🦊 Zowi's Central
* 📁 File: **zowicentral.yml**
* 🔗 URL: https://zowi.gay/

> [!NOTE]
> - No key, 250 requests per minute.
> - Key based, 500 requests per minute (FoxGate+ Non-Extended and Residential Proxy Tools customers).
> - Key based, 1k requests per minute (FoxGate+ Extended customers).
> - Key based, pay-as-you-want, where: $1.99/1k-requests (permanent, user receives a key).
>
> Based in detection about **company** checking, **infrastructure checking** for detecting VPNs and **Residential Proxies providers** (currently: **IPRoyal**, **Proxy-Seller**, **711Proxy** and **Proxies.Fo**, soon more).
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# VLs to add when a player get detected.
vls: "2"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://api.zowi.gay/{IP}?key={KEY}&feature=security"
# Values to check.
values:
    # Fields to check.
    fields:
    - "security.bogon"
    - "security.vpn.detected"
    - "security.proxy.detected"
    - "security.hosting"
    - "security.residential_proxy.detected"
    - "security.abuser.detected"
    - "security.crawler.detected"
    - "security.tor"
    # Type to determine.
    type: boolean
```

# ⛽ 2IP
* 📁 File: **2ip.yml**
* 🔗 URL: https://2ip.io/

> [!NOTE]
> 💼 https://2ip.io/registration/api/
> - 10k requests free per month.
>
> (Based in Billing)
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://api.2ip.io/{IP}?token={KEY}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "asn.hosting"
    # Type to determine.
    type: boolean
```

# ⛽ AbuseIPDB
* 📁 File: **abuseipdb.yml**
* 🔗 URL: https://www.abuseipdb.com/

> [!NOTE]
> 💼 https://www.abuseipdb.com/login
> - 1k daily requests, free account.
> - 10k daily requests, "Basic" plan.
> - 50k daily requests, "Premium" plan.
> - "CUSTOM" daily requests, "Enterprise" plan.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Headers in case is necessary.
#
# Set to: 'headers: []' to disable.
headers:
    'Key': 'YOUR_KEY'
    'Accept': 'application/json'
# URL.
url: "https://api.abuseipdb.com/api/v2/check?ipAddress={IP}"
# Values to check.
values:
    # Fields to check.
    # "bot_status" and "recent_abuse" can probably detect bots, I added for better detection in
    # some services of VPN. If you get false flags of this, delete both values and try.
    fields:
    - "data.isPublic"
    - "data.isTor"
    # Type to determine.
    type: boolean
    # Conditions to flag.
    # Useful in case you need this for an API with score level or conditions based.
    conditions:
        # Bypass
        # Conditions to make player doesn't get detected for this service.
        # Put a valid condition for this. Leave empty for disable this.
        bypass:
            '1':
            - '{data.isWhitelisted}=true'
            - '{data.isTor}=false'
        # Flag
        # Conditions to make flag player in this service.
        # Put a valid condition for this. Leave empty for disable this.
        flag:
            '1':
            - "{data.abuseConfidenceScore}>=75"
```

# ⛽ AntiVPN IO (Paid Service)
* 📁 File: **antivpn-io.yml**
* 🔗 URL: https://www.antivpn.io/

> [!NOTE]
> 💼 https://dash.antivpn.io/

> [!WARNING]
This is a PAID SERVICE. Requires plan "Business" with the price of `$29` and you get `2,000,000` requests/month.
```yaml
# Enable this service?
enabled: false
# Insert your key here.
# Don't delete this field!
key: ""
# Model request to use.
model: "JSON"
# Headers in case is necessary.
headers:
    Authorization: 'Bearer av_live_{KEY}'
# URL.
url: "https://api.antivpn.io/v2/check?ip={IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "proxy"
    # Conditions to flag.
    # Useful in case you need this for an API with score level or conditions based.
    conditions:
        # Bypass
        # Conditions to make player doesn't get detected for this service.
        # Put a valid condition for this. Leave empty for disable this.
        bypass: {}
        # Flag
        # Conditions to make flag player in this service.
        # Put a valid condition for this. Leave empty for disable this.
        flag:
            '1':
            - '{risk_score}>=70'
    # Type to determine.
    type: boolean
```

# ⛽ AntiVPN NET
* 📁 File: **antivpn-net.yml**
* 🔗 URL: https://www.antivpn.net/

> [!NOTE]
> 💼 https://www.antivpn.net/account/
> - 10k requests, free account.
> - 1M-10M requests, paid account.
>
> Removed since `1.1.6`/`1.0.6` _(9/10/2025)_
> "Service unavailable: The service it's down and doesn't seems to be working now."
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://antivpn.net/api/v1/lookup?ip={IP}&key={KEY}&format=-json"
# Values to check.
values:
    # Fields to check.
    fields:
    - "is_proxy"
    # Type to determine.
    type: boolean
```

# ⛽ BanProxy
* 📁 File: **banproxy.yml**
* 🔗 URL: https://www.banproxy.com/

> [!NOTE]
> 💼 https://www.banproxy.com/panel
> - 50 minutly requests, free account.
> - Unlimited requests, paid account.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://banproxy.com/api/{IP}/{KEY}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "proxy"
    - "hosting"
    # Type to determine.
    type: boolean
```

# ⛽ BlackBox
* 📁 File: **blackbox.yml**
* 🔗 URL: https://blackbox.ipinfo.app/

> [!NOTE]
> - Unlimited requests, no key.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "HTML"
# URL.
url: "https://blackbox.ipinfo.app/lookup/{IP}"
# Values to check.
values:
    # Fields to check.
    fields: {}
    # Type to determine.
    type: "Y"
```

# ⛽ BlockListDE
* 📁 File: **blocklistde.yml**
* 🔗 URL: https://lists.blocklist.de/

> [!NOTE]
> - Unlimited requests, no key.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "CONTAINS"
# URL.
url: "https://lists.blocklist.de/lists/all.txt"
# Values to check.
values:
    # Fields to check.
    fields: []
    # Type to determine.
    type: "{IP}"
```

# ⛽ CINSscore
* 📁 File: **cinsscore.yml**
* 🔗 URL: https://cinsscore.com

> [!NOTE]
> - Unlimited requests, no key.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "CONTAINS"
# URL.
url: "https://cinsscore.com/list/ci-badguys.txt"
# Values to check.
values:
    # Fields to check.
    fields: []
    # Type to determine.
    type: "{IP}"
```


# ⛽ FastAsFuck
* 📁 File: **fastasfuck.yml**
* 🔗 URL: https://fastasfuck.net

> [!NOTE]
> - Unlimited requests, no key.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# URL.
url: "https://api.fastasfuck.net/vpn/check/{IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "isVPN"
    # Type to determine.
    type: boolean
```

# ⛽ Focsec [14 days trial] (Paid Service)
* 📁 File: **focsec.yml**
* 🔗 URL: https://focsec.com/

> [!NOTE]
> 💼 https://focsec.com/login
> - 3k daily requests, Lite($29)
> - 1k daily requests, Basic ($49)
> - 25k daily requests, Plus ($89)
> - 1M daily requests, Enterprise.

> [!WARNING]
> This is a **PAID SERVICE**, require starting from **$29 monthly subscription** for using **IP-security** feature. First plan it's **$29** __(Lite)__.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://api.focsec.com/v1/ip/{IP}"
# Headers in case is necessary.
#
# Set to: 'headers: []' to disable.
headers:
    'Authorization': '{KEY}'
# Values to check.
values:
    # Fields to check.
    fields:
    - "is_vpn"
    - "is_proxy"
    - "is_tor"
    - "is_datacenter"
    # Type to determine.
    type: boolean
```

# ⛽ FreeIPAPI
* 📁 File: **freeipapi.yml**
* 🔗 URL: https://freeipapi.com/
* 📃 See more information in https://docs.freeipapi.com/request.html#authorization
* 🏷 Prices and usages: https://freeipapi.com/#pricing

> [!NOTE]
> 💼 https://freeipapi.com/register
>
> - 60 requests per minute, without key.
> - Unlimited requests, "premium" plan.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# Headers in case is necessary.
#
# Set to: 'headers: []' to disable.
#headers:
#   'Authorization': 'Bearer KEY'
#
# Remove comment from above to use key in case
# you has one.
headers: []
# URL.
url: "https://freeipapi.com/api/json/{IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "isProxy"
    # Type to determine.
    type: boolean
```

# ⛽ FunkeMunky
* 📁 File: **funkemunky.yml**
* 🔗 URL: https://funkemunky.cc/

> [!NOTE]
> - 20k montly requests, no key.
> - 150k-2Mo montly requests, paid account.
> - 200 minutly requests, paid account (unlimited).
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# URL.
# Use this for paid account:
# url: "https://funkemunky.cc/vpn?ip={IP}&license={KEY}&cached=USE_WEB_CACHE"
url: "https://funkemunky.cc/vpn?ip={IP}"
# Insert your key here.
# You can use this field in case you
# has a paid account.
key: ""
# Values to check.
values:
    # Fields to check.
    fields:
    - "proxy"
    - "data_center"
    - "vpn"
    # Type to determine.
    type: boolean
```

# ⛽ GetIPIntel
* 📁 File: **getipintel.yml**
* 🔗 URL: https://getipintel.net/

> [!NOTE]
> 💼 https://getipintel.net/free-proxy-vpn-tor-detection-api/#FAQ
> - 500 requests per day and 15 requests per minute - normal.
> - Unknowned requests with a "package".

> [!CAUTION]
> Put a valid email in `key` section, otherwise, the API will auto-ban you from their service.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://check.getipintel.net/check.php?ip={IP}&contact={KEY}&flags=m&format=json"
# Values to check.
values:
    # Fields to check.
    fields:
    - "result"
    # Type to determine.
    type: boolean
```

# ⛽ GreenSnow
* 📁 File: **greensnow.yml**
* 🔗 URL: https://greensnow.com

> [!NOTE]
> - Unlimited requests, no key.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "CONTAINS"
# URL.
url: "https://blocklist.greensnow.co/greensnow.txt"
# Values to check.
values:
    # Fields to check.
    fields: []
    # Type to determine.
    type: "{IP}"
```

# ⛽ GreIP
* 📁 File: **greip.yml**
* 🔗 URL: https://greip.io/

> [!NOTE]
> 💼 https://dashboard.greip.io/login
> - 15k monthly requests, free account.
> - 170k monthly requests, Standard account.
> - 400k monthly requests, Premium account.
> - Unlimited requests, "Pay-as-you-go".
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Headers in case is necessary.
#
# Set to: 'headers: []' to disable.
headers:
    'Authorization': 'Bearer KEY'
# URL.
url: "https://greipapi.com/lookup/ip/threats?ip={IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "data.threats.isProxy"
    - "data.threats.isRelay"
    - "data.threats.isTor"
    - "data.threats.isHosting"
    # Type to determine.
    type: boolean
```

# ⛽ IP2Location
* 📁 File: **ip2location.yml**
* 🔗 URL: https://ip2location.io/

> [!NOTE]
> 💼 https://www.ip2location.io/pricing
> - 1k requests per day, open proxy detection only, no key.
> - 50k requests per month, open proxy detection only, "Free" plan.
> - 150k requests per month, open proxy detection only, "Starter" plan.
> - 300k requests per month, VPN, Tor, residential and other proxy types detected through `is_proxy`, "Plus" plan.
> - 600k requests per month, includes all security flags (`proxy.*` fields), "Security" plan.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
#
# The 'key' parameter is commented here
# because the provider takes in care if it's
# present. If you contains one, just uncomment
# and use it for apply the key.
#
# API key.
#key: "&key=KEY"
key: ""
# URL.
url: "https://api.ip2location.io/?ip={IP}&format=json{KEY}"
# Values to check.
values:
    # Fields to check.
    # "is_proxy" is the only field returned unless you have the "Security" plan.
    fields:
    - "is_proxy"
    - "proxy.is_vpn"
    - "proxy.is_tor"
    - "proxy.is_data_center"
    - "proxy.is_public_proxy"
    - "proxy.is_web_proxy"
    - "proxy.is_residential_proxy"
    - "proxy.is_consumer_privacy_network"
    - "proxy.is_enterprise_private_network"
    - "proxy.is_botnet"
    # Type to determine.
    type: boolean
```

# ⛽ IP-API
* 📁 File: **ip-api.yml**
* 🔗 URL: https://ip-api.com/

> [!NOTE]
> - Unlimited requests, no key.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# URL.
url: "http://ip-api.com/json/{IP}?fields=status,message,proxy,hosting,query"
# Values to check.
values:
    # Fields to check.
    fields:
    - "proxy"
    - "hosting"
    # Type to determine.
    type: boolean
```

# ⛽ IPAPI IS
* 📁 File: **ipapi-is.yml**
* 🔗 URL: https://ipapi.is/

> [!NOTE]
> 💼 https://ipapi.is/app/signup
> - 1k daily requests, free account or without key (IP-based for limit). 
> - 10k daily requests, pay $10 monthly.
> - 20k daily requests, pay $20 monthly.
> - 50k daily requests, pay $50 monthly.
> - 100k daily requests, pay $100 monthly.
> - 2M daily requests, pay $200 monthly.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# You can use this field in case you
# has an account in this page.
key: ""
# URL.
url: "https://api.ipapi.is/?q={IP}&key={KEY}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "is_datacenter"
    - "is_tor"
    - "is_proxy"
    - "is_vpn"
    - "is_abuser"
    - "is_bogon" # Read more about this in https://ipgeolocation.io/blog/bogon-ip-addresses
    # Type to determine.
    type: boolean
```

# ⛽ IP-Check
* 📁 File: **ip-check.yml**
* 🔗 URL: https://ip-check.net/how-to-use-apis.php

> [!NOTE]
> - Unlimited requests, no key.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "HTML"
# URL.
url: "https://ip-check.net/api/proxy-detect.php?ip={IP}"
# Values to check.
values:
    # Fields to check.
    fields: []
    # Type to determine.
    type: boolean
```

# ⛽ IPDetective
* 📁 File: **ipdetective.yml**
* 🔗 URL: https://ipdetective.io/

> [!NOTE]
> 💼 https://ipdetective.io/login
> - 1k daily requests, free account.
> - 30k daily requests, basic account.
> - 80k daily requests, premium account.
> - 200k daily requests, enterprise account.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Headers in case is necessary.
#
# Set to: 'headers: []' to disable.
headers:
    'x-api-key': 'KEY'
# URL.
url: "https://api.ipdetective.io/ip/{IP}?info=true"
# Values to check.
values:
    # Fields to check.
    fields:
    - "type"
    # Type to determine.
    type: ["vpn", "datacenter", "bot", "proxy"]
```

# ⛽ IPGeolocation (Paid Service)
* 📁 File: **ipgeolocation.yml**
* 🔗 URL: https://ipgeolocation.io/

> [!NOTE]
> 💼 https://ipgeolocation.io/login
> - 150k monthly requests, Bronze ($15)
> - 1M monthly requests, Solver ($65)
> - 6M monthly requests, Gold ($200)
> - 120M+ monthly requests, Enterprise.

> [!WARNING]
> This is a **PAID SERVICE**, require starting from **$15 monthly subscription** for using **IP-security** feature. First plan it's **$15** __(Bronze)__.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://api.ipgeolocation.io/ipgeo?apiKey={KEY}&ip={IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "security.is_tor"
    - "security.is_proxy"
    - "security.is_cloud_provider"
    - "security.is_known_attacker"
    - "security.is_anonymous"
    # Type to determine.
    type: boolean
```

# ⛽ IPHub
* 📁 File: **iphub.yml**
* 🔗 URL: https://iphub.info/

> [!NOTE]
> 💼 https://iphub.info/login
> - 1k daily requests, free account.
> - 10k-200k daily requests, paid account.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Headers in case is necessary.
#
# Set to: 'headers: []' to disable.
headers:
    'X-Key': 'KEY'
# URL.
url: "https://v2.api.iphub.info/ip/{IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "block"
    # Type to determine.
    type: boolean
```

# ⛽ IPHunter
* 📁 File: **iphunter.yml**
* 🔗 URL: https://www.iphunter.info/

> [!NOTE]
> 💼 https://www.iphunter.info/user/register
> - 1k daily requests, free account.
> - 60k-20M daily requests, paid account.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Headers in case is necessary.
#
# Set to: 'headers: []' to disable.
headers:
    'X-Key': 'KEY'
# URL.
url: "https://www.iphunter.info:8082/v1/ip/{IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "data.block"
    # Type to determine.
    type: boolean
```

# ⛽ IPLocate
* 📁 File: **iplocate.yml**
* 🔗 URL: https://www.iplocate.io/

> [!NOTE]
> 💼 https://www.iplocate.io/account
> - 50 daily requests, no account.
> - 1k daily requests, free account.
> - 100k-5m requests, paid account.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: "" #"?apikey=YOUR_KEY"
# URL.
url: "https://iplocate.io/api/lookup/{IP}"
# Values to check.
values:
    # Fields to check.
    # "bot_status" and "recent_abuse" can probably detect bots, I added for better detection in
    # some services of VPN. If you get false flags of this, delete both values and try.
    fields:
    - "privacy.is_abuser"
    - "privacy.is_hosting"
    - "privacy.is_icloud_relay"
    - "privacy.is_proxy"
    - "privacy.is_tor"
    - "privacy.is_vpn"
    # Type to determine.
    type: boolean
```

# ⛽ IPQualityScore
* 📁 File: **ipqualityscore.yml**
* 🔗 URL: https://www.ipqualityscore.com/

> [!NOTE]
> 💼 -https://www.ipqualityscore.com/user/dashboard
> - 5k monthly requests, free account.
> - 500k monthly requests, "SMB Basic" plan.
> - 1M monthly requests, "SMB Premium" plan.
> - 4M monthly requests, "SMB Enhanced" plan.
> - "CUSTOM" monthly requests, "Enterprise" plan.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://ipqualityscore.com/api/json/ip/{KEY}/{IP}?strictness=0&allow_public_access_points=true"
# Values to check.
values:
    # Fields to check.
    # "bot_status" and "recent_abuse" can probably detect bots, I added for better detection in
    # some services of VPN. If you get false flags of this, delete both values and try.
    fields:
    - "proxy"
    - "vpn"
    - "tor"
    - "bot_status"
    - "is_crawler"
    - "recent_abuse"
    - "active_vpn"
    - "active_tor"
    # Type to determine.
    type: boolean
    # Conditions to flag.
    # Useful in case you need this for an API with score level or conditions based.
    conditions:
        # Bypass
        # Conditions to make player doesn't get detected for this service.
        # Put a valid condition for this. Leave empty for disable this.
        bypass:
            '1':
            - "{fraud_score}<=30"
            - "{mobile}=true"
        # Flag
        # Conditions to make flag player in this service.
        # Put a valid condition for this. Leave empty for disable this.
        flag:
            '1':
            - "{fraud_score}>=88"
```

# ⛽ IPQuery
* 📁 File: **ipquery.yml**
* 🔗 URL: https://ipquery.io/

> [!NOTE]
> - Unlimited requests, no key.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# URL.
url: "https://api.ipquery.io/{IP}?format=json"
# Values to check.
values:
    # Fields to check.
    fields:
    - "risk.is_vpn"
    - "risk.is_tor"
    - "risk.is_datacenter"
    - "risk.is_proxy"
    # Type to determine.
    type: boolean
```

# ⛽ IPRegistry
* 📁 File: **ipregistry.yml**
* 🔗 URL: https://ipregistry.co/

> [!NOTE]
> - Check it here: https://ipregistry.co/pricing/
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://api.ipregistry.co/{IP}?fields=security&key={KEY}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "security.is_abuser"
    - "security.is_attacker"
    - "security.is_cloud_provider"
    - "security.is_proxy"
    - "security.is_relay"
    - "security.is_tor"
    - "security.is_tor_exit"
    - "security.is_vpn"
    - "security.is_threat"
    # Type to determine.
    type: boolean
```

# ⛽ IPRisk
* 📁 File: **iprisk.yml**
* 🔗 URL: https://api.iprisk.info/

> [!NOTE]
> - Unlimited requests, no key.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# URL.
url: "https://api.iprisk.info/v1/{IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "vpn"
    - "data_center"
    - "open_proxy"
    # Type to determine.
    type: boolean
```

# ⛽ IPStack
* 📁 File: **ipstack.yml**
* 🔗 URL: https://ipstack.com/

> [!NOTE]
> 💼 https://ipstack.com/signup/free
> - 100 monthly requests, free account.
> - 50k monthly requests, basic account.
> - 500k monthly requests, professional account.
> - 2M monthly requests, professional plus account.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://api.ipstack.com/{IP}?access_key={KEY}&security=1"
# Values to check.
values:
    # Fields to check.
    fields:
    - "security.is_proxy"
    - "security.is_crawler"
    - "security.is_tor"
    - "security.hosting_facility"
    # Type to determine.
    type: boolean
```

# ⛽ IsProxyIP
* 📁 File: **isproxyip.yml**
* 🔗 URL: https://isproxyip.com/

> [!NOTE]
> 💼 https://isproxyip.com/member
> - Too expensive for say all: https://isproxyip.com/pricing
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://api.isproxyip.com/v1/check.php?key={KEY}&ip={IP}&format=json"
# Values to check.
values:
    # Fields to check.
    # "bot_status" and "recent_abuse" can probably detect bots, I added for better detection in
    # some services of VPN. If you get false flags of this, delete both values and try.
    fields:
    - "proxy"
    # Type to determine.
    type: boolean
```

# ⛽ MarvinMC
* 📁 File: **marvinmc.yml**
* 🔗 URL: https://marvinmc.dev

> [!NOTE]
> - Unlimited requests, no key.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "HTML"
# URL.
url: "https://marvinmc.dev/proxy?ip={IP}"
# Values to check.
values:
    # Fields to check.
    fields: {}
    # Type to determine.
    type: "true"
```

# ⛽ MerakiStudios
* 📁 File: **merakistudios.yml**
* 🔗 URL: https://pav.merakistudios.dev/

> [!NOTE]
> 💼 https://pav.merakistudios.dev/dashboard
> - 100 daily requests, no account.
> - 1k daily requests, free account.
> - Unlimited requests, premium account.
>
> Removed since `1.2.0-pre6`/`1.0.9-pre7` _(25/06/2026)_
> "Service isn't anymore an antivpn blocker: The service removed AntiVPN endpoints."
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: "" #"?key=YOUR_KEY"
# URL.
url: "https://pav.merakistudios.dev/api/{IP}"
# Values to check.
values:
    # Fields to check.
    # "bot_status" and "recent_abuse" can probably detect bots, I added for better detection in
    # some services of VPN. If you get false flags of this, delete both values and try.
    fields:
    - "types"
    # Type to determine.
    type: ["hosting", "vpn"]
    # Conditions to flag.
    # Useful in case you need this for an API with score level or conditions based.
    conditions:
        # Bypass
        # Conditions to make player doesn't get detected for this service.
        # Put a valid condition for this. Leave empty for disable this.
        bypass: {}
        # Flag
        # Conditions to make flag player in this service.
        # Put a valid condition for this. Leave empty for disable this.
        flag:
            '1':
            - "{suspiciousLevel}=2"
```

# ⛽ MITL
* 📁 File: **mitl.yml**
* 🔗 URL:  https://antivpn.mitl.it/api/v1/checkip

> [!NOTE]
> - Unlimited requests, no key.
>
> Removed since `1.1.9`/`1.0.7` _(23/01/2026)_
> "Service unavailable: The service it's down and doesn't seems to be working now."
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# URL.
url: "https://antivpn.mitl.it/api/v1/checkip?ip={IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "isVPN"
    # Type to determine.
    type: boolean
```

# ⛽ Negativity API
* 📁 File: **negativity-api.yml**
* 🔗 URL: https://negativity.fr/

> [!NOTE]
> - Unlimited requests, no key.
>
> Readded since `1.1.9`/`1.0.7` _(23/01/2026)_
> "Service available again: The service was down before and now seems to be working again."
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# URL.
url: "https://api.negativity.fr/ip/{IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "proxy"
    - "vpn"
    - "hosting"
    # Type to determine.
    type: boolean
```

# ⛽ NoProxy (Paid Service)
* 📁 File: **noproxy.yml**
* 🔗 URL: https://www.okaeri.cloud/services/noproxy

> [!NOTE]
> 💼 https://console.okaeri.cloud/

> [!WARNING]
This is a **PAID SERVICE**, require minimum from `5 PLN` monthly subscription for having requests. Every `5 PLN`, will gives `5k` more of requests.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://api.noproxy.okaeri.cloud/v1/{IP}"
# Headers in case is necessary.
#
# Set to: 'headers: []' to disable.
headers:
    'Authorization': '{KEY}'
# Values to check.
values:
    # Fields to check.
    fields:
    - "risks.proxy"
    - "risks.asn"
    - "risks.provider"
    - "risks.abuser"
    - "suggestions.block"
     # Conditions to flag.
    # Useful in case you need this for an API with score level or conditions based.
    conditions:
        # Bypass
        # Conditions to make player doesn't get detected for this service.
        # Put a valid condition for this. Leave empty for disable this.
        bypass: {}
        # Flag
        # Conditions to make flag player in this service.
        # Put a valid condition for this. Leave empty for disable this.
        flag:
            '1':
            - "{score.noproxy}>=75"
            '2':
            - "{score.abuseipdb}>=75"
    # Type to determine.
    type: boolean
```

# ⛽ PaperStream Intel
* 📁 File: **paperstream.yml**
* 🔗 URL: https://paperstream.dev/intel

> [!NOTE]
> - 1.000 requests per minute.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# VLs to add when a player get detected.
vls: "2"
# URL.
url: "https://intel.paperstream.dev/v1/ip/{IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "proxy"
    - "tor"
    - "vpn"
    - "hosting"
    # Conditions to flag.
    # Useful in case you need this for an API with score level or conditions based.
    conditions:
        # Flag
        # Conditions to make flag player in this service.
        # Put a valid condition for this. Leave empty for disable this.
        flag:
            '1':
            - "{score}>=75"
    # Type to determine.
    type: boolean
```

# ⛽ ProtectCord
* 📁 File: **protectcord.yml**
* 🔗 URL: https://protectcord.com/discord

> [!NOTE]
> - 10 requests per minute, key required.
> - Unlimited requests per minute, pay.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://api.protectcord.com/checkip/{IP}?key={KEY}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "is_bogon"
    - "is_crawler"
    - "is_datacenter"
    - "is_tor"
    - "is_proxy"
    - "is_vpn"
    - "is_abuser"
    # Type to determine.
    type: boolean
```

# ⛽ ProxyCheck
* 📁 File: **proxycheck.yml**
* 🔗 URL: https://proxycheck.io/

> [!NOTE]
> 💼 https://proxycheck.io/pricing
> - 100 daily requests, no key.
> - 1k daily requests, free account.
> - 10k-512m daily requests, paid account.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://proxycheck.io/v3/{IP}?key={KEY}&short=1"
# Values to check.
values:
    # Fields to check.
    fields:
    - "detections.proxy"
    - "detections.vpn"
    - "detections.tor"
    - "detections.hosting"
    - "detections.anonymous"
    - "detections.compromised"
    # Conditions to flag.
    # Useful in case you need this for an API with score level or conditions based.
    conditions:
        # Bypass
        # Conditions to make player doesn't get detected for this service.
        # Put a valid condition for this. Leave empty for disable this.
        bypass: {}
        # Flag
        # Conditions to make flag player in this service.
        # Put a valid condition for this. Leave empty for disable this.
        flag:
            '1':
            - "{detections.risk}>=75"
    # Type to determine.
    type: boolean
```

# ⛽ ProxyRadar
* 📁 File: **proxyradar.yml**
* 🔗 URL: https://proxyradar.io/

> [!NOTE]
> 💼 https://proxyradar.io/login
> - 1k daily requests, free account.
> - 10k daily requests, "Personal" plan.
> - 50k daily requests, "Pro" plan.
> - 100k daily requests, "Business" plan.
> - 200k daily requests, "Enterprise" plan.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://proxyradar.io/v1/check?key={KEY}&ip={IP}&format=json"
# Values to check.
values:
    # Fields to check.
    fields:
    - "proxy"
    # Type to determine.
    type: boolean
```

# ⛽ Rayzs DE
* 📁 File: **rayzsde.yml**
* 🔗 URL: https://www.rayzs.de/

> [!NOTE]
> - Unlimited requests, no key.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "HTML"
# URL.
url: "https://www.rayzs.de/provpn/api/proxy.php/?a={IP}"
# Values to check.
values:
    # Fields to check.
    fields: {}
    # Type to determine.
    type: boolean
```

# ⛽ SkyDB
* 📁 File: **skydb.yml**
* 🔗 URL: http://ipcheck.skydb.de/

> [!NOTE]
> - Unlimited requests, no key.

> [!WARNING]
> This service it's **disabled by default** because **their big delay of response**.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# URL.
url: "http://ipcheck.skydb.de/getinfo?ip={IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "Hosting"
    - "Proxy"
    - "VPN"
    - "TOR"
    # Type to determine.
    type: boolean
```

# ⛽ TCPShield
* 📁 File: **tcpshield.yml**
* 🔗 URL: https://tcpshield.com

> [!NOTE]
> - 20 requests per minute.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "CONTAINS"
# URL.
url: "https://tcpshield.com/blocklist.txt"
# Values to check.
values:
    # Fields to check.
    fields: []
    # Type to determine.
    type: "{IP}"
```

# ⛽ VPNAPI
* 📁 File: **vpnapi.yml**
* 🔗 URL: https://vpnapi.io/

> [!NOTE]
> 💼 https://vpnapi.io/signup
> - 100 daily requests, no key.
> - 1k daily requests, free account.
> - 10k-200k daily requests, paid account.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Set empty to don't use one. Don't delete this field!
key: ""
# URL.
url: "https://vpnapi.io/api/{IP}?key={KEY}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "security.vpn"
    - "security.proxy"
    - "security.tor"
    - "security.relay"
    # Type to determine.
    type: boolean
```

# ⛽ VPN-API XYZ
* 📁 File: **vpnapi-xyz.yml**
* 🔗 URL: https://vpn-api.xyz/
* 🔑 Autokey: https://vpn-api.xyz/getkey.php

> [!NOTE]
> 💼 https://vpn-api.xyz/dashboard
> - Unlimited requests, no key.
>
> Removed since `1.1.6`/`1.0.6` _(9/10/2025)_
> "Service unavailable: The service it's down and doesn't seems to be working now."
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://vpn-api.xyz/detector?key={KEY%}&host={IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "is_proxy"
    # Type to determine.
    type: boolean
```

# ⛽ VPNBlocker
* 📁 File: **vpnblocker.yml**
* 🔗 URL: https://vpnblocker.net/

> [!NOTE]
> 💼 https://vpnblocker.net/
> - 500 monthly requests, no key/free.
> - Unlimited requests, paid.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Headers in case is necessary.
#
# Set to: 'headers: []' to disable.
headers:
    'X-API-KEY': 'KEY'
# URL.
url: "https://api.vpnblocker.net/v2/json/{IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "host-ip"
    # Type to determine.
    type: boolean
```

# ⛽ VPNDetection
* 📁 File: **vpndetection.yml**
* 🔗 URL: https://vpndetection.io/

> [!NOTE]
> 💼 https://vpndetection.io/pricing
> - 10 requests per day, tor and relay options (vpn flag available until you reach the ratelimit/out-of-quota), non-key usage.
> - 50k requests per month, tor and relay options (vpn flag available until you reach the ratelimit/out-of-quota), "Free" plan.
> - 100k-5M requests per month, includes all security flags, "Data" plan.
> - Pay-as-you-want requests per month, includes all security flags, "Enterprise" plan.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# VLs to add when a player get detected.
vls: "2"
# Insert your key here.
# Don't delete this field!
key: ""
# URL.
url: "https://api.vpndetection.io/{IP}"
# Headers in case is necessary.
#
# Set to: 'headers: []' to disable.
headers:
    'X-Api-Key': '{KEY}'
# Values to check.
values:
    # Fields to check.
    fields:
    - "is_vpn"
    - "is_relay"
    - "is_tor"
    - "is_hosting"
    - "is_resproxy"
    - "is_dcproxy"
    - "is_mobproxy"
    - "is_ispproxy"
    - "is_pubproxy"
    # Type to determine.
    type: boolean
```

# ⛽ ZombieBot
* 📁 File: **zombiebot.yml**
* 🔗 URL: https://antivpn.zombiebot.pl/check/

> [!NOTE]
> - Unlimited requests, no key.
```yaml
# Enable this service?
enabled: true
# Model request to use.
model: "JSON"
# URL.
url: "https://antivpn.zombiebot.pl/check/{IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - vpn
    # Type to determine.
    type: boolean
```