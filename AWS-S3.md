### Install necessary package

```bash
composer require league/flysystem-aws-s3-v3 "1.*"
```

This will install a required package needed for uploading your files into S3.

### Enable public readable buckets

Use the following bucket policy.

```json
{
    "Version": "2008-10-17",
    "Statement": [
        {
            "Sid": "AllowPublicRead",
            "Effect": "Allow",
            "Principal": {
                "AWS": "*"
            },
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::bucket/*"
            ]
        }
    ]
}
```

> Replace `bucket` with your bucket name.

- [Thanks Ariejan De Vroom - Source](https://www.devroom.io/2010/12/24/public-readable-amazon-s3-bucket-policy/)