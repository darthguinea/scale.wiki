  * [Disks](#disks)
      * [Disks Params](#disks-params)
      * [Disks Functions](#disks-functions)
      * [Function Parameters](#function-parameters)
      * [Disks Examples](#disks-examples)


## Disks:

Importing:

```python
from scale.server.disks import Disks
```


### Disks Parameters

No parameters for Disks

| Parameter | Required | Default Value | Description |
| --- | --- | --- | --- |


### Disks Functions

| Function | Description |
| --- | --- | --- |
| add() | Create virtual disk |
| get() | Return disks object |


#### Function Parameters

| Function | Params             | Default       | Description                                   |
| ---      | ---                | ---           | ---                                           |
| add()    | name               | None          | Device Name                                   |
|          | volume_size        | 8Gb           | Disk Size                                     |
|          | device             | '/dev/sda1'   | System device, e.g. /dev/xvda, /dev/sda1      |
|          | encrypted          | False         | Encrypt disk                                  |
|          | volume_type        | gp2           | Can be 'standard'|'io1'|'gp2'|'sc1'|'st1'     |
|          | iops               | 100           | Only required when volume_type is iops        |
|          |                    |                                                               |
| get()    |                    |               | Return devices                                |


# Disks Examples:

```python
from scale.server.disks import Disks
from scale.server.server import Server

disks = Disks()

disks.add(volume_size=100, device='/dev/sda1')
disks.add(volume_size=1024, device='/dev/xvdf')

Server(keypair='stage', ec2_environment='default', region='us-west-1', **disks=disks.get()**).create()

```