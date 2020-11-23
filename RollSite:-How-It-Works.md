## Overview
RollSite is a cross-site communication engine written in python and scala. It uses gRPC to do the actual communications.

# Python Code
Python is used in actual senders and actual receivers. These senders / receivers are 'eggs' which also deal with computing / storage tasks.

# Scala Code
Scala is used in mid-way. A close analogy of RollSite is an application level (layer 7) router.

Following is the interactive details of mid-way service:![RollSite Scala CheatSheet](https://github.com/WeBankFinTech/eggroll/blob/feature-2.3-docs/doc/img/rollsite-scala-cheatsheet.png)