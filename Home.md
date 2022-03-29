# Welcome
Welcome to the openargus clients wiki!  Here we'll try to use GitHub to develop some new features.

In preparation for Argus 4.0 we're going to move some of ArgusPro's features to the open source, such as json processing and importing other flow data into the Argus processing system.

Argus 4.0 is focused on generating argus data in endpoints.  This is critical to getting the granular visibility for real cyber detection and forensics.  As a part of improving visibility throughout the network, we're also going to import data from other flow systems.  In particular, we'll want to import Zeek connection logs as many organizations generate Zeek data.

## Converting Zeek conn.logs to Argus

Argus can natively read Netflow V 4,5 and flow-tools flow formats.  And as of argus-clients.3.0.8.4 argus can convert json formatted Zeek conn.logs into Argus binary formats using our existing program raconvert.1 ... Json because we added json processing into the argus client library, but we can just as easily do non-json formats as well.

We extended raconvert.1 to take in a conversion map, using the '-f conversion.map' command-line option.  And the specific support for converting zeek con logs is done through the support/Config/raconvert.zeek.conf file.  This sample raconvert conversion map, should work for all the basic zeek conn.log variables, and as new are added, this file will need to be updated.

