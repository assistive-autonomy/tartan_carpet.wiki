
# Data pipeline
TODO


# EIDF

## How I (Hector Cruz) configured S3


To be able to use S3 via EIDF, I had to follow these [guidelines](https://docs.eidf.ac.uk/services/s3/) from EIDF documentation. Once finished, I end up with credentials saved in `~/.aws/credentials`. As this was a test, I created an account named `dataset_asssets` with 5 TB and unlimited bucket creation. The assumtion was no bucket data limit was required (I think)

I followed this [tutorial](https://docs.eidf.ac.uk/services/s3/tutorial/) to set up an S3 bucket via aws CLI and upload an boject using python aws library `boto3`. I created a bucket named `bucketa` and did a test upload based on the following script

```python
import boto3

# Weird errro happen if this cfg is not passed to boto3
from botocore.config import Config
config = Config(
    request_checksum_calculation="when_required",
    response_checksum_validation="when_required",
)

# I guess boto3 knows the location of the credentials 
s3 = boto3.resource('s3', config=config)

bucket_name = 'bucket'
file = '/some_path/random/random.pcd`
label_key = 'amazing'
bucket = s3.Bucket(bucket_name)
bucket.upload_file(file, label_key)

```

Then I confirm the upload by listing the asset and watch terminal prints

```python
for obj in bucket.objects.all():
    print(f'{obj.key}')

```


Because this data need to get accessed by SegmentsAI web tool, I went ahead and followed EIDF Acccess polcies expalantion and use the one that "gives public read acccess to bucket":

```bash
aws s3pi put-bucket-policy --bucket bucketa --policy "$(cat bucket-policy.json)"
```
Where `bucket-policy.json` was:

```json
{
 "Version": "2012-10-17",
 "Statement": [
  {
    "Effect": "Allow",
    "Principal": "*",
    "Action": ["s3:ListBucket"],
    "Resource": [
      f"arn:aws:s3::eidfXX1:somebucket"
    ]
  },
  {
    "Effect": "Allow",
    "Principal": "*",
    "Action": ["s3:GetObject"],
    "Resource": [
      f"arn:aws:s3::eidfXX1:somebucket/*"
    ]
   }
 ]
}
```



