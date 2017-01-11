  * [Security Groups](#security-groups)
      * [Security Group Params](#security-group-params)
      * [Security Group Functions](#security-group-functions)
      * [Security Group Examples](#security-group-examples)
          * [Adding Rules](#adding-rules)
          * [Deleting Rules](#deleting-rules)
          * [Deleting All Rules](#deleting-all-rules)


## Security Groups:

Importing:

```python
from scale.security.security_group import SecurityGroup
```


### Security Group Params

| Parameter | Required | Default Value | Description |
| --- | --- | --- | --- |
| ec2_environment | N | 'default' | Set the AWS environment, profiles are in ~/.aws/credentials |
| region | N | 'us-west-1' | Set AWS region, i.e. `us-east-1`, `us-west-2` |
| group_id | **Y**  | None | Security Group Id *Either group_id or name must be specified* |
| name | **Y** | None | Security Group Name *Either group_id or name must be specified* |
| description | Y | None | Description of the security group |
| vpc_id | N | None | The VPC Id to associate the security group with |
| rules=[] | N | None | List of rules to add to the Security Group |


### Security Group Functions

| Function | Description |
| --- | --- |
| create() | Create Security Group | 
| add() | Add list of rules |
| add_rule() | Add single rule |
| delete() | Delete list of rules |
| delete_rule() | Delete single rule |
| delete_all_rules() | Delete all of the rules associated to the SG |
| delete_group() | Delete the security group |
| get_existing_sg_id() | Find security group using name |


`.create()` does not have any parameters, it creates the Security Group based on the values passed into the class.
```
sg = SecurityGroup()
sg.create()
```


`.add_rule()` is used to add a rule to a security group manually
```
.add_rule(self, 
            group_id=None, 
            ip="127.0.0.1/32", 
            from_port=80, 
            to_port=80, 
            protocol="tcp")
```           


### Security Group Examples:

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
from scale.security.security_group import SecurityGroup

rules = [{"IP": "10.0.2.1/32", 'FromPort': "80", 'ToPort': "80", 'Protocol': "tcp"}, 
        {"IP": "172.16.32.1/32", 'FromPort': "80", 'ToPort': "80", 'Protocol': "tcp"}]

sg = SecurityGroup(name='p-web', region='us-west-1', 
                        description='web server sg', rules=rules)

sg.create()

sg.delete_all_rules()
```
