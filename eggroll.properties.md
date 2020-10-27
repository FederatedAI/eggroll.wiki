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
| 4  | eggroll.core.security.crt.path  | (N/A)  | N  | The path of server certificate  | secure channel  |
| 5  | eggroll.core.security.key.path  | (N/A)  | N  | The path of server private key  | secure channel  |
| 6  |   |   |   |   |   |
| 6  |   |   |   |   |   |
| 6  |   |   |   |   |   |
| 6  |   |   |   |   |   |

