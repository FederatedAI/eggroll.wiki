## Design Considerations
Let's rethink how your home router works. When you try to visit an intranet site, say 192.168.0.1, your router probably knows where it is and directs the traffic there; but now you try to visit github, your router has no idea where it is and it redirects those traffic to the default gateway. The story continues and loops in someway until some wise router knows where github is, and finally it transmits those traffic to github.

RollSite is a 7-layer router-alike application and it works just as your home router.


## Configurations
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

There are 2 nodes on top level: `route_table` and `permission`. `permission` defines if communications are allowed between 2 sites and it is temporarily deprecated. Discussion below focuses on `route_table` part.