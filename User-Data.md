* [User Data](#user-data)
    * [User Data Params](#user-data-params)
    * [User Data Functions](#user-data-functions)
    * [User Data Examples](#user-data-examples)


## User Data

Importing:
```python
from scale.utils.user_data import UserData
```

### User Data Params

** UserData() ** Does not have any parameters.


### User Data Functions

| Function | Params             | Default       | Description                                     |
| ---      | ---                | ---           | ---                                             |
| create() | name               | 'ubuntu'      | Name of the data file to use (under scale/data) |
|          | params             | None          | File variables i.e. {environment} params = { 'environment': 'stage' } , see data/ubuntu file for example and examples below |
|          |                    |               |                                                 |
| open()   | name               | None          | External file to open, can be used for params   |


### User Data Examples

```python
from scale.utils.user_data import UserData

ud = UserData()

params = {
    'encrypted_data_bag': ud.open('~/.chef/encrypted_data_bag'),
    'role': 'RoleWeb',
    'validation_key': ud.open('~/.chef/validation_key'),
    'org': 'my_organisation',
    'chef_url': 'https://chef-server.mydomain.com',
    'environment': 'stage'
    }

my-user-data = ud.create(user_file='ubuntu', params=params)
```

