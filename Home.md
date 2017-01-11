# Scale (README.md)

Use this applcation to deploy or update EC2 servers, Autoscaling groups, Security Groups etc. You can now scale all of your AWS systems using simple scripts and basic configirations


Table of contents
=================

  * [Installation](#installation)
  * [Basic Usage](#basic-usage)
  * [Server](https://github.com/darthguinea/scale/wiki/Server)
  * [Disks](https://github.com/darthguinea/scale/wiki/Disks)
  * [Security Groups](https://github.com/darthguinea/scale/wiki/Security-Groups)
  * [S3 Buckets](https://github.com/darthguinea/scale/wiki/S3-Buckets)
  * [Tags](https://github.com/darthguinea/scale/wiki/Tags)
  * [User Data](https://github.com/darthguinea/scale/wiki/User-Data)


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

