  * [Tags](#Tags)
      * [Tags Functions](#tags-functions)
      * [Tags Examples](#tags-examples)
          * [Example server deploy] (#example-server-deploy)
          * [Example iterator deploy] (#example-iterator)


## Tags:

Importing

```python
from scale.utils.tags import Tags
```


| Function              | Param         | Required      | Description                                           |
| ---                   | ---           | ---           | ---                                                   |
| exists()              | name=None     | Y             | Does the tag exist?                                   |
|                       |               |               |                                                       |
| add()                 | name=None     | Y             | Tag Name, i.e. Environment                            |
|                       | value=None    |               | Tag value, i.e. 'stage'                               |
|                       |               |               |                                                       |
| get()                 |               |               | Return list of tags                                   |
|                       |               |               |                                                       |

### Tags Examples: 

#### Example server deploy
```python
from scale.utils.tags import Tags
from scale.server.server import Server

my_tags = Tags()

my_tags.add('chef_role', 'webserver')
my_tags.add('environment', 'stage')

Server(keypair='stage', 
       ec2_environment='default', 
       region='us-west-1', 
       **tags=my_tags**).create()
```

#### Example iterator
```python
from scale.utils.tags import Tags

my_tags = Tags()

my_tags.add('chef_role', 'webserver')
my_tags.add('environment', 'stage')

for tag in my_tags:
    print tag

print len(my_tags)
```