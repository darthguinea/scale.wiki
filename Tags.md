## Tags:

Importing

```python
from scale.utils.tags import Tags
```

### Tags Examples: 

```python
from scale.server.server import Server

my_tags = Tags()

my_tags.add('chef_role', 'webserver')
my_tags.add('environment', 'stage')

Server(keypair='stage', 
       ec2_environment='default', 
       region='us-west-1', 
       **tags=my_tags.get()**).create()
```

