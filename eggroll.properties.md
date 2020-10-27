## Configuration style
`eggroll.properties` uses typical `k=v` style as inferred by its filename extension.

## Naming conventions
The key of each configuration item follows this naming convention:
`eggroll.${module}.${conf_key_seperated_by_dot}`

For example, `eggroll.session.processors.per.node` can be explained as this:

fixed: `eggroll`

module: `session`

conf_key: `processors.per.node`


The value of each configuration item is in free style. Actual data type will be explained and converted in usage. The default value can be found in `conf_keys.py` and `ConfKeys.scala`. If the default values from `conf_keys.py` and `ConfKeys.scala` differs, the actual value depends of the actual usage: whether it is used in python or jvm. If it happens, please give us a feedback in issue zone.

## Configurations: