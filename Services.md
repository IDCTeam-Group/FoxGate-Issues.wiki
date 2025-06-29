This it's an alternative page to view all real comments for our default services.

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

# ⛽ AntiVPN IO
* 📁 File: **antivpn-io.yml**
* 🔗 URL: https://www.antivpn.io/

> [!NOTE]
> 💼 https://dash.antivpn.io/
> - 15k mothly requests, free account.
> - 2M-10M monthly requests, paid account.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Headers in case is necessary.
#
# Set to: 'headers: []' to disable.
# How to get a key here? Easy, when you
# create a server, this send you a command,
# you only need to copy the code (key) and
# replace 'KEY' for that code. REMOVE
# THE COMMAND NAME AND / WHEN YOU COPY!
#
# Example value:
# 'Bearer XXXXXXXX'
headers:
    'Authorization': 'Bearer KEY'
# URL.
url: "https://connection.antivpn.io/api/check?ip={IP}"
# Values to check.
values:
    # Fields to check.
    fields:
    - "VPN"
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
* 📁 File: **antivpn-net.yml**
* 🔗 URL: https://ip2location.io/

> [!NOTE]
> 💼 https://ip2location.io/sign-up
> - 500 requests per day, no key, only proxy detection.
> - 30k monthly requests, "free" plan, basic vpn detection.
> - 150k monthly requests, "starter" plan, basic vpn detection.
> - 300k monthly requests, "plus" plan, advanced vpn detection.
> - 600k monthly requests, "security" plan, full vpn detection.
```yaml
# Enable this service?
enabled: false
# Model request to use.
model: "JSON"
# Insert your key here.
# Don't delete this field!
#
# I changed here because if "key" parameters is
# in the URL, this make like this is trying to
# use a key. Delete '#' under and delete 'key: ""',
# remember to replace 'KEY' with your API key.
#key: "&key=KEY"
key: ""
# URL.
url: "https://api.ip2location.io/?ip={IP}&format=json{KEY}"
# Values to check.
values:
    # Fields to check.
    # "is_proxy" only field if you don't has "Security" plan, the
    # others if you pay 499$ for this...
    fields:
    - "is_proxy"
    - "proxy.is_vpn"
    - "proxy.is_tor"
    - "proxy.is_public_proxy"
    - "proxy.is_web_proxy"
    - "proxy.is_web_crawler"
    - "proxy.is_residential_proxy"
    - "proxy.is_botnet"
    - "proxy.is_spammer"
    - "proxy.is_scanner"
    - "proxy.is_consumer_privacy_network"
    - "proxy.is_enterprise_private_network"
    - "proxy.is_data_center"
    # Type to determine.
    type: boolean
```