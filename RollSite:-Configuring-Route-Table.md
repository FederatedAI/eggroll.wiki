## Design Considerations
Let's remind how your home router works. When you try to visit an intranet site, say 192.168.0.1, your router probably knows where it is and directs the traffic there; but now you try to visit github, your router has no idea where it is and it redirects those traffic to the default gateway. The story continues and loops in someway until some wise router knows where github is, and finally it transmits those traffic to github.

RollSite is a 7-layer router-alike application and it works just as your home router.


## Configurations
Here is an example route table: