  * [Route53 DNS](#Route53-(DNS))
      * [Route53 Params](#security-group-params)
      * [Route53 Functions](#route53-functions)
      * [Route53 Examples](#route53-examples)
          * [Adding Rules](#adding-rules)
          * [Deleting Rules](#deleting-rules)
          * [Deleting All Rules](#deleting-all-rules)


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

| Function              | Required      | Param         | Description                                           |
| ---                   | ---           | ---           | ---                                                   |
| add                   |               | name=None     | Bucket name, can also be passed into constructor      |
|                       | Y             | files=[]      | List of files to upload                               |
|                       | N             | location=''   | Location in bucket `example/folder/file_loc`          |
|                       |               |               |                                                       |
| delete_files()        | N             | name=None     | Bucket name, can also be passed into constructor      |
|                       | Y             | files=[]      | Files to be deleted from S3 bucket                    |


`.add_rule()` is used to add a rule to a security group manually
```
.add_rule(self, 
            group_id=None, 
            ip="127.0.0.1/32", 
            from_port=80, 
            to_port=80, 
            protocol="tcp")
```           


### Route53 Examples:

Create security group & server then add the security group to the server:
```python
from scale.server.server import Server
from scale.security.security_group import SecurityGroup


rules = [{"IP": "10.0.2.1/32", 'FromPort': "80", 'ToPort': "80", 'Protocol': "tcp"},
        {"IP": "172.16.32.1/32", 'FromPort': "80", 'ToPort': "80", 'Protocol': "tcp"}]


my_sg_id = SecurityGroup(name='p-web', 
                            region='us-west-1', 
                            description='web server sg', 
                            rules=rules).create()

Server(keypair='stage', security_groups=[my_sg_id], 
                ec2_environment='default', region='us-west-1', 
                name='my_awesome_server').create()

```


#### Adding Rules:
```python
sg = SecurityGroup(name='p-web', region='us-west-1', description='web server sg')

rules = [{"IP": "10.0.2.1/32", 'FromPort': "80", 'ToPort': "80", 'Protocol': "tcp"}, 
        {"IP": "172.16.32.1/32", 'FromPort': "80", 'ToPort': "80", 'Protocol': "tcp"}]

sg.add(rules=rules)
```



#### Deleting Rules:
```python
sg = SecurityGroup(name='p-web', region='us-west-1', description='web server sg')

sg.add(rules=rules)

sg.delete(rules=[{"IP": "172.16.32.1/32", 'FromPort': "80", 'ToPort': "80", 'Protocol': "tcp"}])
```



#### Deleting All Rules:
This is an example of creating a `Security Group`, adding rules to it, then deleting all of the rules:
```python

```
