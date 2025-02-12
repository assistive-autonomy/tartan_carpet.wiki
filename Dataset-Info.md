
# Data pipeline
TODO


# EIDF

## How I (Hector Cruz) configured S3


To be able to use S3 via EIDF, I had to follow these [guidelines](https://docs.eidf.ac.uk/services/s3/) from EIDF documentation. Once finished, I end up with credentials saved in `~/.aws/credentials`. As this was a test, I created an account named `dataset_asssets` with 5 TB and unlimited bucket creation. The assumtion was no bucket data limit was required (I think)

I followed this [tutorial](https://docs.eidf.ac.uk/services/s3/tutorial/) to set up an S3 bucket via aws CLI and upload an boject using python aws library `boto3`. I created a bucket named `bucketa` and did a test upload based on the following script

```python
import boto3

# I guess boto3 knows the location of the credentials 
s3 = boto3.resource('s3')

bucket_name = 'bucket'
file = '/some_path/random/random.pcd`
label_key = 'amazing'
bucket = s3.Bucket(bucket_name)
bucket.upload_file(file, label_key)

```

Because this data need to get accessed by SegmentsAI web tool, we had to find a way to expose it

As stated in the tutorial 

