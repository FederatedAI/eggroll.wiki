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
          "ip": "192.168.0.100"
        }
      ],
      "service1": [
        {
          "port": 9470,
          "ip": "192.168.0.200"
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

There are 2 nodes on top level: `route_table` and `permission`. `permission` defines if communications are allowed between 2 sites and it is temporarily deprecated. Discussion below focuses on the `route_table` part.

2.2. Route Table Explained
All routing decisions are base on [`dst` of `Metadata` in the proxy protocol](https://github.com/WeBankFinTech/eggroll/blob/e1350a05622e4dc078884a664be7f28681da6d55/proto/core/proxy.proto#L58). `dst` is a [`Topic` message](https://github.com/WeBankFinTech/eggroll/blob/e1350a05622e4dc078884a664be7f28681da6d55/proto/core/proxy.proto#L35). For the routing scenario we are discussing, we can focus on `partyId` and `role`.

Now let's see the above route table example again. The direct sub-node of `route_table` part are `default`, `10001` and `10002`. These are `partyId`s and they are the **1st priority** for routing. Amongst these `partyId`s, RollSite first search for an exact match (192.168.0.1 in your home router), and if there is none, RollSite will use `default` (default gateway in your home router). What if there is neither exact match nor `default`? RollSite throws an error.