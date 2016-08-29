This is an informal notes page. I am using it to keep track of configuration steps while I work towards scheduling and running big RenderToolbox3 jobs on AWS.

# S3 Bucket and File System Config.
One thing we need for scheduling and running big jobs is a persistent place to store input and output files.

We can use S3 for this.  We can mount an S3 bucket as part of the file system using [yas3fs](https://github.com/danilop/yas3fs).  Since S3 works by REST, the file system operations can be a little slow.  Especially for lots of small files.  But the functionality seems to be there.

In addition, we can set up yas3fs as a "cluster" file system, allowing multiple clients to connect and see updates made by each other.  So compute nodes and workstations can share the bucket.

## Instructions
I followed the instructions in the official [README](https://github.com/danilop/yas3fs/blob/master/README.md) and [wiki](https://github.com/danilop/yas3fs/wiki/mini-How-to-create-a-yas3fs-%22cluster%22-on-Amazon-Linux).  

These instructions mostly worked.  I hit a few small bumps, but found enough help in the [Issues](https://github.com/danilop/yas3fs/issues) to get things working on AWS, my iMac, and my Linux notebook.

## AWS Config.
I had to set up a few things throughout our AWS account.

I am using istances with our IAM Role called `ecsInstanceRole`.  This has access to policies for S3 access and communicating by message queues:
 - `AmazonSQSFullAccess`
 - `AmazonSNSFullAccess`
 - `AmazonS3FullAccess`

I created a "Topic" to use for messaging between clients that want to access the "cluster" file system:
 - Go to SNS console, create a "Topic".
 - Open the topic for everyone
 - Remember the ARN for this topic.  Mine happened to be `arn:aws:sns:us-east-1:547825153113:render-toolbox-working-topic`

Go to S3 console, create a bucket to share:
 - Open the bucket for Registered AWS users
 - Remember the bucket url.  Mine happened to be `s3://render-toolbox-working`
