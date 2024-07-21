# Oxalis Minimal configuration (oxalis.conf): 

 `oxalis.keystore {
    path="PXXXXXXXX_XXXX_XX.p12"
    password = "XXXXXXXXXXXX"
    key.alias = XXXX
    key.password = "XXXXXXXXXXXX"
} `

`oxalis.logging.config = logback-oxalis-outbound.xml`

`oxalis.path.inbound = "D:/peppol/outbound-files/"`


# Oxalis Standard configuration(oxalis.conf): 

 `oxalis.keystore {
    path="PXXXXXXXX_XXXX_XX.p12"
    password = "XXXXXXXXXXXX"
    key.alias = XXXX
    key.password = "XXXXXXXXXXXX"`
} `

`oxalis.logging.config = logback-oxalis-outbound.xml`

`oxalis.path.inbound = "D:/peppol/outbound-files/"`

`oxalis.http.timeout.connect=3300000`

`oxalis.http.timeout.read=3300000`

`oxalis.http.pool.validate_after_inactivity=3300000`

`oxalis.http.pool.time_to_live=3300000`

`lookup.locator.busdox.maxRetries=1`

`lookup.locator.busdox.timeout=30`

`lookup.locator.bdxl.maxRetries=1`

`lookup.locator.bdxl.timeout=30`

# Additional Details:
Please refer to the basic documentation in [https://github.com/OxalisCommunity/oxalis/blob/master/doc/installation.md](https://github.com/OxalisCommunity/oxalis/blob/master/doc/installation.md)

