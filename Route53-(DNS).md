  * [Route53 DNS](#Route53-(DNS))
      * [Route53 Params](#security-group-params)
      * [Route53 Functions](#route53-functions)
      * [Route53 Examples](#route53-examples)
          * [Private Zone](#private-zone)
          * [Hosted Zone](#hosted-zone)
          * [Delete Zone](#hosted-zone)


## Route53 (DNS):

Importing:

```python
from scale.net.route53 import Route53

route = Route53()
```


### Route53 Params

| Parameter | Required | Default Value | Description |
| --- | --- | --- | --- |
| ec2_environment | N | 'default' | Set the AWS environment, profiles are in ~/.aws/credentials |
| region | N | 'us-west-1' | Set AWS region, i.e. `us-east-1`, `us-west-2` |


### Route53 Functions

| Function              | Param         | Required      | Description                                           |
| ---                   | ---           | ---           | ---                                                   |
| create_zone()         | name=None     | Y             | Hosted zone name (example.com)                        |
|                       | private=False | N             | If the record is for a private hosted zone or not     |
|                       |               |               |                                                       |
| delete_zone()         | name=None     | Y             | Hosted zone name (example.com)                        |
|                       | private=False | N             | If the record is for a private hosted zone or not     |
|                       |               |               |                                                       |
| add()                 | name=None     | Y             | DNS Name to add                                       |
|                       | type='A'      | N             | Name type ('SOA'|'A'|'TXT'|'NS'|'CNAME'|'MX'|'NAPTR'|'PTR'|'SRV'|'SPF'|'AAAA')                                            |
|                       | address=None  | Y             | IP, CNAME address (e.g 10.0.2.1 / myaddr.example.com) |
|                       | weight=10     | N             | For MX records                                        |
|                       | ttl=300       | N             | Time To Live (Default 5 minutes)                      |
|                       | private=False | N             | If the record is for a private hosted zone or not     |
|                       | comment=None  | N             | Comment                                               |
|                       |               |               |                                                       |
| delete()              | name=None     | Y             | Hosted zone name (example.com)                        |
|                       | private=False | N             | If the record is for a private hosted zone or not     |


### Route53 Examples:

#### Private Zone
```
from scale.net.route53 import Route53

route = Route53()

route.create_zone(name='example.com', private=True)
route.add(name='vpn.example.example.com', address='10.0.2.1', private=True)
route.delete(name='vpn.example.example.com', address='10.0.2.1', private=True)
```

#### Hosted Zone
```
from scale.net.route53 import Route53

route = Route53()

route.create_zone(name='web.example.com')
route.add(name='server1.web.example.com', '123.123.123.123')
route.add(name='server2.web.example.com', '123.123.123.123')
```

#### Delete Hosted Zone
**Warning** - This will delete all host records associated with this zone as well as the hosted zone itself.
```
from scale.net.route53 import Route53

route = Route53()

route.delete_zone(name='web.example.com')
```