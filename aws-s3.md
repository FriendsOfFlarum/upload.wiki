## Enable public readable buckets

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