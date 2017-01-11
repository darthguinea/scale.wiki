# Scale (README.md)

Use this applcation to deploy or update EC2 servers, Autoscaling groups, Security Groups etc. You can now scale all of your AWS systems using simple scripts and basic configirations


Table of contents
=================

  * [Installation](#installation)
  * [Basic Usage](#basic-usage)
  * [User Data](#user-data)
      * [User Data Params](#user-data-params)
      * [User Data Functions](#user-data-functions)
      * [User Data Examples](#user-data-examples)




## Installation

Download the latest source, and unzip:
```bash
wget -qO- -O scale.zip https://github.com/darthguinea/scale/archive/master.zip && unzip scale.zip && cd scale-master
```

In the scale folder using terminal run:
```bash
python setup.py install
```


Create an .py file (in this case, example.py), 
be warned that this will build a server when you execute it:
```bash
cat >> example.py << EOF
from scale.server.server import Server

Server(keypair='stage', ec2_environment='default', region='us-west-1', name='my_awesome_server').create()
EOF

python example.py
```


## User Data

Importing:
```python
from scale.utils.user_data import UserData
```

### User Data Params

| Parameter             | Required |     Default Value  | Description           |
| ---                   | ---      |      ---           | ---                   |
| user_data_file        | Y        | 'ubuntu'           |                       |
| org                   | Y        | 'my_org'           |                       |
| environment           | Y        | 'stage'            |                       |
| enc_data_bag          | N        | None               |                       |
| validation_key        | Y        | None               |                       |
| chef_url              | Y        | None               |                       |
| chef_role             | Y        | None               |                       |


### User Data Functions

| Function | Description |
| --- | --- |
| create() | Create and return user data | 


### User Data Examples

```python
from scale.utils.user_data import UserData
ud = UserData()
ud.create()
```


