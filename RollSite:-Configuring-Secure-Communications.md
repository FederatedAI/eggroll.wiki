## Copying Certificates

Users please copy CA certificate, private key and public key to a certain dir. We recommend users put their certificates into a folder.

## Modifying `eggroll.properties`

The following items are required to be added or modified in `eggroll.properties`:

``` properties
# suppose your certs in /path/to/certs
# certificates in pem format
eggroll.rollsite.secure.port=9371
eggroll.core.security.client.ca.crt.path=/path/to/certs/ca.crt
eggroll.core.security.client.crt.path=/path/to/certs/public.crt
eggroll.core.security.client.key.path=/path/to/certs/private.key
```


## Modifying route table

Users need to modify their route table when they need to use secure connection. e.g.:

``` json
# suppose your default gateway is at `exchange.com:9371`
"default":
  {
    "default":[
      {
        *"is_secure": true,* # this is the new line
        "ip": "exchange.com",
        "port": 9371
      }
    ]
  }
```