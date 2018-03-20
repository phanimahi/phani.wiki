# Hello this is for the functions
*hai*


```
    import boto3
    import os
    import uuid

    def lambda_handler(event, context):
        # Get the service client.
        s3 = boto3.client('s3')

        # Generate a random S3 key name
        upload_key = uuid.uuid4().hex
        bucket_name = event['bucket_name']
        # Generate the presigned URL for put requests
       presigned_url = s3.generate_presigned_url(
           ClientMethod='put_object',
           Params={
                'Bucket': bucket_name,
                'Key': upload_key,
           },
           HttpMethod = 'PUT'
        )

        # Return the presigned URL
        return {
            "upload_url": presigned_url
        }

```
_You **can** combine them_

As Kanye West said:

> We're **living** the future so
> the present is our past.