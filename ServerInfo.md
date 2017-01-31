  * [ServerInfo](#serverinfo)
      * [Info Params](#security-group-params)
      * [Route53 Functions](#route53-functions)


## ServerInfo:

Search for servers or return instance information

Importing:

```python
from scale.info.filters import Filters
from scale.info.server_info import ServerInfo
```


### ServerInfo Params

| Parameter | Required | Default Value | Description |
| --- | --- | --- | --- |
| ec2_environment | N | 'default' | Set the AWS environment, profiles are in ~/.aws/credentials |
| region | N | 'us-west-1' | Set AWS region, i.e. `us-east-1`, `us-west-2` |
| filters=[]| N | [] | Pass in a filter to use when searching for servers |

### Examples

#### Searching for servers

You can retrieve server information from scale like so, here, we are searching for servers called 'web*' that are in a stage environment in the web group:
```python
from scale.utils.tags import Tags
from scale.info.filters import Filters
from scale.info.server_info import ServerInfo

tags = Tags()

tags.add('Environment', 'stage')
tags.add('Group', 'web')

f = Filters(name='web*', tags=tags)
si = ServerInfo(filters=f)

print si.instances()

print si.count()
```
