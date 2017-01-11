* [Autoscaling Params](#autoscaling-params)
* [Autoscaling Functions](#autoscaling-functions)
* [Autoscaling Examples](#autoscaling-examples)


Importing:
```python
from scale.autoscaling.autoscaling import Autoscaling
```


### Autoscaling Params:


| Parameter             | Required |     Default Value  | Description           |
| ---                   | ---      |      ---           | ---                   |
| ec2_environment       | N        | 'default'          |                       |
| region                | N        | 'us-east-1'        |                       |
| name                  | Y        |  None              |                       |
| ami                   | N        | 'ami-d8bdebb8'     |                       |
| instance_type         | N        | 't2.micro'         |                       |
| keypair               | Y        | 'stage'            |                       |
| disks                 | N        | []                 |                       |
| security_group_ids    | N        | []                 |                       |
| user_data             | N        | None               |                       |
| desired_capacity      | N        | 0                  |                       |
| min                   | N        | 0                  |                       |
| max                   | N        | 0                  |                       |
| azs                   | N        | []                 |                       |



### Autoscaling Functions:

| Function | Description |
| --- | --- |
| create() | Create Autoscaling Group | 


### Autoscaling Examples:

```python
from scale.autoscaling.autoscaling import Autoscaling


asg = Autoscaling(name='s-asg-nginx', region='us-west-1', desired_capacity=0, min=1, max=5)

asg.create()
```

