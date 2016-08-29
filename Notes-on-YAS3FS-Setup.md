This is an informal notes page. I am using it to keep track of configuration steps while I work towards scheduling and running big RenderToolbox3 jobs on AWS.

# S3 Bucket and File System Config.
One thing we need for scheduling and running big jobs is a persistent place to store input and output files.

We can use S3 for this.  We can mount an S3 bucket as part of the file system using [yas3fs](https://github.com/danilop/yas3fs).  Since S3 works by REST, the file system operations can be a little slow.  Especially for lots of small files.  But the functionality seems to be there.

## Instructions
I followed the instructions in the official [README](https://github.com/danilop/yas3fs/blob/master/README.md) and [wiki](https://github.com/danilop/yas3fs/wiki/mini-How-to-create-a-yas3fs-%22cluster%22-on-Amazon-Linux).