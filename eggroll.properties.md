## Configuration File Style
`eggroll.properties` uses typical `k=v` style as inferred by its filename extension.

## Naming Conventions
The key of each configuration item follows this naming convention:
`eggroll.${module}.${conf_key_seperated_by_dot}`

For example, `eggroll.session.processors.per.node` can be explained as this:

fixed: `eggroll`

module: `session`

conf_key: `processors.per.node`


The value of each configuration item is in free style. Actual data type will be explained and converted in usage. The default value can be found in `conf_keys.py` and `ConfKeys.scala`. If the default values from `conf_keys.py` and `ConfKeys.scala` differs, the actual value depends of the actual usage: whether it is used in python or jvm. If it happens, please give us a feedback in issue zone.

## Common Configurations:

| #  | key  | default value | mandatory (Y/N) | description | comments |
|---|---|---|---|---|---|
| 1  | eggroll.logs.dir  | (N/A) | Y | Eggroll's logs dir, a path where logs generates | |
| 2  | eggroll.data.dir  | (N/A) | Y | Eggroll's data dir, a path where data locates  |  |
| 3  | eggroll.core.security.ca.crt.path  | (N/A)  | N  | The path of CA certificate to verify client certificate | secure channel  |
| 4  | eggroll.core.security.crt.path  | (N/A)  | N  | The path of server certificate (used when accepting an RPC request)  | secure channel  |
| 5  | eggroll.core.security.key.path  | (N/A)  | N  | The path of server private key  | secure channel  |
| 6  | eggroll.core.security.client.ca.crt.path  | (N/A) | N |The path of CA certificate to verify server certificate | secure channel |
| 7  | eggroll.core.security.client.crt.path  | (N/A)  | N  | The path of client certificate (used when initiating an RPC request)  | secure channel |
| 8  | eggroll.core.security.key.path  | (N/A)  | N  | The path of client private key  | secure channel  |
| 9  | eggroll.resourcemanager.clustermanager.host  | (N/A)  | Y  | Host of Cluster Manager  |   |
| 10 | eggroll.resourcemanager.clustermanager.port  | (N/A)  | Y  | Port of Cluster Manager  |   |
| 11 | eggroll.resourcemanager.nodemanager.port  | (N/A)  | Y  | Port of Node Manager  |   |
| 12 | eggroll.resourcemanager.process.tag  | (N/A)  | N  | A tag in command line to distinguish different instances of CM / NM / RS  |   |
| 13 | eggroll.session.start.timeout.ms  | 20_000  | N  | Timeout in ms to get or create a new session  | overridden in default conf file with 180_000  |
| 14 | eggroll.session.stop.timeout.ms  | 20_000  | N  | Timeout in ms to stop a session  |   |
| 15 | eggroll.session.processors.per.node  | (N/A)  | Y | Number of processors started of each node for a session | explicitly written to 4 in default conf file  |
| 16 | eggroll.rollpair.transferpair.sendbuf.size  | 250_000  | N  | Batch size of data transfer WITHIN A CLUSTER  |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
| 17 |   |   |   |   |   |
