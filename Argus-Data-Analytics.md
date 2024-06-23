# Argus Data Analytics

## Argus Data Formats

### JSON Output Format

All ra* programs can now support writing output as Json.  The types of output argus-3.x supported was space separated, comma separated, any token separated files, along with XML output.  XML has lost its usefulness with the introduction of Json, and with the use of CSV and Json as the primary input formats for AI/ML routines, argus-clients have made the shift to supporting Json as its primary output.

```
apophis:22 carter$ racluster -m smac dmac -r argus.2024.06.22.11.55.00 -s stime dur smac dmac spkts dpkts sbytes dbytes - ether src c0:95:6d:69:30:7e
            StartTime        Dur             SrcMac             DstMac  SrcPkts  DstPkts     SrcBytes     DstBytes 
06/22.11:55:42.132230 232.181702  c0:95:6d:69:30:7e  01:00:5e:00:00:fb       19        0         4658            0
06/22.11:56:00.503604 202.053040  c0:95:6d:69:30:7e  33:33:00:00:00:01        7        0          842            0
06/22.11:55:42.132375 232.181610  c0:95:6d:69:30:7e  33:33:00:00:00:fb       19        0         5038            0
06/22.11:56:57.316237  89.057327  c0:95:6d:69:30:7e  3c:7d:0a:18:25:15        6        4          460          328

```

```

apophis:22 carter$ racluster -M json -m smac dmac -r argus.2024.06.22.11.55.00 -s stime dur smac dmac spkts dpkts sbytes dbytes - ether src c0:95:6d:69:30:7e
{ "type":"flow","stime":"06/22.11:55:42.132230","dur":232.181702,"smac":"c0:95:6d:69:30:7e","dmac":"01:00:5e:00:00:fb","spkts":19,"dpkts":0,"sbytes":4658,"dbytes":0 }
{ "type":"flow","stime":"06/22.11:56:00.503604","dur":202.053040,"smac":"c0:95:6d:69:30:7e","dmac":"33:33:00:00:00:01","spkts":7,"dpkts":0,"sbytes":842,"dbytes":0 }
{ "type":"flow","stime":"06/22.11:55:42.132375","dur":232.181610,"smac":"c0:95:6d:69:30:7e","dmac":"33:33:00:00:00:fb","spkts":19,"dpkts":0,"sbytes":5038,"dbytes":0 }
{ "type":"flow","stime":"06/22.11:56:57.316237","dur":89.057327,"smac":"c0:95:6d:69:30:7e","dmac":"3c:7d:0a:18:25:15","spkts":6,"dpkts":4,"sbytes":460,"dbytes":328 }

```


Argus has also modified its ArgusLabel structure to support Json formatted strings.  ra* programs still support the original Metadata standards for Labels, but if there is json, the clients will process it correctly.  This is important for argus aggregators.  When an aggregator merges two flow records together, the labels will be merged.  Label merging involves rejecting duplicate labels and sub-labels, so the aggregator will need to parse the Metadata or Json, then combine the two flow records labels, and then regenerate a valid label.  In argus v5.0, the label will be regenerated as Json.


## Argus Data Features

## Behavioral Baselines

## Behavioral Anomaly Detection

