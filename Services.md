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