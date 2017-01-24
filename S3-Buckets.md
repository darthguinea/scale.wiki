* [S3 Bucket Params](#s3-bucket-params)
* [S3 Bucket Functions](#s3-bucket-functions)
* [S3 Bucket Examples](#s3-bucket-examples)
        * [Example Function Mode](#example-function-mode)
        * [Example Constructor Mode](#example-constructor-mode)


## S3 Bucket:

Importing:
```python
from scale.storage.s3_bucket import S3Bucket
```


## S3 Bucket Params:

| Parameter             |     Default Value   | Required   | Description           |
| ---                   | ---                 | ---        | ---                   |
| ec2_environment       | 'default'           |      N     |                       |
| region                | 'us-east-1'         |      N     |                       |
| name                  | None                |      N     |                       |


## S3 Bucket Functions:


| Function              | Param         | Required      | Description                                           |
| ---                   | ---           | ---           | ---                                                   |
| uploaded_files        | name=None     | N             | Bucket name, can also be passed into constructor      |
|                       | files=[]      | Y             | List of files to upload                               |
|                       | location=''   | N             | Location in bucket `example/folder/file_loc`          |
|                       |               |               |                                                       |
| delete_files()        | name=None     | N             | Bucket name, can also be passed into constructor      |
|                       | files=[]      | Y             | Files to be deleted from S3 bucket                    |


## S3 Bucket Examples:

### Example Function Mode
```python
from scale.storage.s3_bucket import S3Bucket

s3 = S3Bucket()

files = [
    'README.md',
    'setup.py'
    ]

s3.create_bucket(name='this-is-my-bucket')

s3.upload_files(name='this-is-my-bucket', files=files)

s3.delete_files(name='this-is-my-bucket', files=files)

s3.delete_bucket(name='this-is-my-bucket')
```

### Example Constructor Mode

```python
from scale.storage.s3_bucket import S3Bucket

s3 = S3Bucket(name='this-is-my-bucket')

files = [
    'README.md',
    'setup.py'
    ]

s3.create_bucket()

s3.upload_files(files=files)

s3.delete_files(files=files)

s3.delete_bucket(name='another-bucket')
```


