
# Data pipeline
TODO


# EIDF

## Configuring S3 notes (Hector)


To be able to use S3 via EIDF, I had to follow these [guidelines](https://docs.eidf.ac.uk/services/s3/) from EIDF documentation. Once finished, I end up with credentials saved in `~/.aws/credentials`. As this was a test, I created an account named `dataset_assets` with 5 TB and unlimited bucket creation. The assumption was no bucket data limit was required (I think)

I followed this [tutorial](https://docs.eidf.ac.uk/services/s3/tutorial/) to set up an S3 bucket via aws CLI and upload an object using the python aws library `boto3`. I created a bucket named `bucketa` and did a test upload based on the following script.

```python
import boto3

# A weird error happens if this configuration is not passed to boto3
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

Then, I confirm the upload by listing the asset and watching the terminal prints.

```python
for obj in bucket.objects.all():
    print(f'{obj.key}')

```


Because this data needs to be accessed by the SegmentsAI web tool, I went ahead and followed the EIDF access policies explanation and used the one that "gives public read access to bucket" You will get this error when trying to download the file; otherwise:

```bash
wget https://s3.eidf.ac.uk/eidf.................
--2025-02-13 12:03:24--  https://s3.eidf.ac.uk/..........
Resolving s3.eidf.ac.uk (s3.eidf.ac.uk)... 129.215.62.132, 129.215.62.130
Connecting to s3.eidf.ac.uk (s3.eidf.ac.uk)|129.215.62.132|:443... connected.
HTTP request sent, awaiting response... 403 Forbidden
2025-02-13 12:03:24 ERROR 403: Forbidden.

```
Set policy 

```bash
aws s3pi put-bucket-policy --bucket bucketa --policy "$(cat bucket-policy.json)"
# Note: EIDF tutorial missed the 's3api' command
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
      "arn:aws:s3::eidfXX1:bucketa"
    ]
  },
  {
    "Effect": "Allow",
    "Principal": "*",
    "Action": ["s3:GetObject"],
    "Resource": [
      "arn:aws:s3::eidfXX1:bucketa/*"
      # EIDF had an error setting and `f` at the beginning: f"arn:aws:s3::eidfXX1:somebucket/*"
    ]
   }
 ]
}
```

`eidfxx1` was changed with our current EIDF project name - hidden in this explanation for security purposes.


I then used previously extracted rosbag's data, uploaded it to the EIDF s3 and created a Segment AI 3D sample.

Uploading and creating were without issues, but the Segments web tool didn't seem to like them. The images displayed a constant loading sign.

According to Segment's API documentation, they did [mention](https://sdkdocs.segments.ai/en/latest/client.html#create-a-sample) checking S3 bucket CORS settings before uploading(???)

After looking at the crazy documentation about CORS, the only parameter that seemed logical to set was `“AllowedOrigins":"*"`. Anyway, I took a configuration sample from the documentation and applied it with `boto3`. But first, I wanted to makes sure where were the current CORS settings on the bucket

```python3
import boto3
from botocore.exceptions import ClientError


bucket_name='bucketa'

# Retrieve the CORS configuration
s3 = boto3.client('s3')
try:
    response = s3.get_bucket_cors(Bucket=bucket_name)
    print(response)
except ClientError as e:
    print (e.response)
```

To my surprise, the return said that no CORS settings were even set 😢 

```bash
{'Error': {'Code': 'NoSuchCORSConfiguration', 'Message': None, 'BucketName': 'dataseta'}, 'ResponseMetadata': {'RequestId': 'tx00000b1a958d6836c34ed-0067addb40-12847787-default', 'HostId': '', 'HTTPStatusCode': 404, 'HTTPHeaders': {'content-length': '259', 'x-amz-request-id': 'tx00000b1a958d6836c34ed-0067addb40-12847787-default', 'accept-ranges': 'bytes', 'content-type': 'application/xml', 'date': 'Thu, 13 Feb 2025 11:45:04 GMT'}, 'RetryAttempts': 0}}
```

So, I defined what I thought it made sense :)

```python
cors_configuration = {
    'CORSRules': [{
        'AllowedHeaders': ['*'],
        'AllowedMethods': ['GET', 'PUT'],
        'AllowedOrigins': ['*'],
        'ExposeHeaders': [],
        'MaxAgeSeconds': 3000
    }]
}

# Set the CORS configuration
s3.put_bucket_cors(Bucket=bucket_name,
                   CORSConfiguration=cors_configuration)

try:
    response = s3.get_bucket_cors(Bucket=bucket_name)
    print(response)
except ClientError as e:
    print (e.response)
        # return []
```

After this, the SegmentsAI web tool was happy, and all the data was loaded correctly!

Then Alex became curious about our URLs. He decided to do a cyber security investigation and realised that if someone had the link, or even worse, the project and bucket name. They could list all of our assets from the web browser...

Now, I have to find out what is wrong with this.

I think the culprit is the IAM policy I set with `aws s3api` previously; let's see

After doing some trial-and-error, I found that this policy setting prevents non-authorised users from listing the bucket assets/files:

```python

bucket_policy = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3::EIDFxyz:bucketa/*"
            ]
        }
    ]
}
```



For future reference, the difference between this policy and the previous one is that I removed the first `"Statement"` where we allowed everyone (`"Principal": "*"`) to list all objects in our bucket (`"Action": ["s3:ListBucket"]`). 

Another way to set up the policy with aws CLI
```bash
aws put-bucket-policy --bucket <bucketname> --policy "$(cat bucket-policy.json)"
```


