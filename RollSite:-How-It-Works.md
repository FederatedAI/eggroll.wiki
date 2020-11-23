## Overview
RollSite is a cross-site communication engine written in python and scala. It uses gRPC to do the actual communications.

# Python Code
Python is used in actual senders and actual receivers. These senders / receivers are 'eggs' which also deal with computing / storage tasks.

# Scala Code
Scala is used in mid-way. You can imagine it as a application level (7-layer) router.