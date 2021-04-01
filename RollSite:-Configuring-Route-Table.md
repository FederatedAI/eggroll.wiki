## 1. Design Considerations
Let's rethink how your home router works. When you try to visit an intranet site, say 192.168.0.1, your router probably knows where it is and directs the traffic there; but now you try to visit github, your router has no idea where it is and it redirects those traffic to the default gateway. The story continues and loops in someway until some wise router knows where github is, and finally it transmits those traffic to github.

RollSite is a 7-layer router-alike application and it works just as your home router.


## 2. Configurations
### 2.1. Example
Here is an example route table:
```json

{
  "route_table":
  {
    "default":
    {
      "default":[
        {
          "port": 9370,
          "ip": "www.example.com"
        }
      ]
    },
    "10001":
    {
      "default":[
        {
          "port": 9370,
          "ip": "www.example.com"
        }
      ]
    },
    "10002":
    {
      "default": [
        {
          "port": 9370,
          "ip": "192.168.0.10"
        }
      ],
      "service1": [
        {
          "port": 9470,
          "ip": "192.168.0.20"
        }
      ],
      "service2": [
        {
          "port": 9570,
          "ip": "192.168.0.30",
          "is_secure": true
        }
      ]
    }
  },
  "permission":
  {
    "default_allow": true
  }
}
```

There are 2 nodes on top level: `route_table` and `permission`. `permission` defines if communications are allowed between 2 sites and it is temporarily deprecated. Discussion below focuses on the `route_table` section.

### 2.2. Routing Explained
All routing decisions are base on [`dst` of `Metadata` in the proxy protocol](https://github.com/WeBankFinTech/eggroll/blob/e1350a05622e4dc078884a664be7f28681da6d55/proto/core/proxy.proto#L58). `dst` is a [`Topic` message](https://github.com/WeBankFinTech/eggroll/blob/e1350a05622e4dc078884a664be7f28681da6d55/proto/core/proxy.proto#L35). For the routing scenario we are discussing, we can focus on `partyId` and `role`.

Let's revisit the route table example above. The direct sub-node of `route_table` section are `default`, `10001` and `10002`. These are `partyId`s in the protocol and they are the **1st priority** for routing. Amongst these `partyId`s, RollSite first search for an exact match (192.168.0.1 in your home router), and if there is none, RollSite will use `default` (default gateway in your home router). What if there is neither exact match nor `default`? RollSite reports an error.

Now that we have found the `partyId`, say `10002`, the next step is to see which service (or role in the federated learning context) should the packet be forwarded to. `role` in the protocol is used for this routing decision (well, a legacy name though ..), i.e. the **2nd priority**. The matching principle is exactly the same as `partyId` matching. Let's see some examples.


| # | partyId | partyId match? (1st priority) | role (service name) | role (service name) match? (2nd priority) | final route          |
|---|---------|-------------------------------|---------------------|-------------------------------------------|----------------------|
| 1 | 10002   | exact match                   | service1            | exact match                               | 192.168.0.20:9470    |
| 2 | 10002   | exact match                   | random_service      | not found, using default                  | 192.168.0.10:9370    |
| 3 | 9999    | not match, using default      | service2            | not found, using default                  | www.example.com:9370 |


### 2.3. Configurations of a site
Use `partyId`=default, `role`=default as an example. Details of this partyId-role pair is an JsonArray, and in this JsonArray are JsonObjects. This is reserved for future features. For now you can use only 1 JsonObject in this JsonArray.
Followings are possible keys in site configurations:
| # |  key name  | value type | meaning                                                               | default value |
|---|------------|------------|-----------------------------------------------------------------------|---------------|
| 1 | ip         | string     | ip / hostname                                                         | <N/A>         |
| 2 | port       | int        | port                                                                  | <N/A>         |
| 3 | is_secure  | boolean    | Whether to use a secure (TLS) connection when connecting to this site | `false`       |
| 4 | is_polling | boolean    | Whether this is a polling client                                      | `false`       |

