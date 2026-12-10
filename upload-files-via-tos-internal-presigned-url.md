# Upload files by using an internal TOS presigned URL

Store files in a private Torch Object Storage (TOS) bucket in the same region as the ModelArk service you access. Then, generate `GET` presigned URLs with the internal TOS endpoint and use those URLs to pass files to ModelArk over the private network.

A generated presigned URL looks like this:

```text
https://<YOUR_PRIVATE_BUCKET>.tos-ap-southeast-1.ibytepluses.com/path/to/object?...signature...
```

This method provides the following benefits:

* The source file is not directly accessible from the public network. Access is authorized only through the presigned URL, which improves data security.

* When the URL uses the internal endpoint supported by your environment, file transfer can avoid public network traffic, reducing network costs and improving transfer efficiency.

> **Note**

> The TOS bucket and the ModelArk service must be in the same region.

## Step 1: Generate an internal TOS presigned URL

For an object that has already been stored in TOS, generate a GET presigned URL that is used only for reading the object.

Configure the following environment variables:

```bash
# TOS access credentials (Access Key / Secret Key)
export TOS_ACCESS_KEY="YOUR_TOS_ACCESS_KEY"
export TOS_SECRET_KEY="YOUR_TOS_SECRET_KEY"

# ModelArk API Key
export ARK_API_KEY="YOUR_ARK_API_KEY"
```

The following example uses a video file:

```Python
import os
import tos
from tos.enum import HttpMethodType

ak = os.getenv("TOS_ACCESS_KEY")
sk = os.getenv("TOS_SECRET_KEY")
endpoint = "tos-ap-southeast-1.ibytepluses.com"  # Internal TOS endpoint for the ap-southeast-1 Region.
region = "ap-southeast-1"                        # Keep the bucket and ModelArk service in the same Region.
bucket_name = "<YOUR_PRIVATE_BUCKET>"             # Replace with the actual bucket name.
object_key = "path/to/object.mp4"                 # Replace with the actual object path.

if not ak or not sk:
    raise ValueError("Missing TOS_ACCESS_KEY or TOS_SECRET_KEY")
client = tos.TosClientV2(ak, sk, endpoint, region)
output = client.pre_signed_url(
    HttpMethodType.Http_Method_Get,
    bucket_name,
    object_key,
    expires=3600,  # Presigned URL validity period in seconds.
)
print(output.signed_url)
```

> **Tip**

> Presigned URLs are valid only for a limited period. You can set the validity period by using the `expires` parameter. For details, see [General presigned (Python SDK)](https://docs.byteplus.com/en/docs/tos/Normal-pre-signature-python-sdk).

Sample output:

```text
https://<YOUR_PRIVATE_BUCKET>.tos-ap-southeast-1.ibytepluses.com/path/to/object?...signature...
```

> The URL must use the internal TOS endpoint that matches the region where you access ModelArk.

## Step 2: Call ModelArk with the presigned URL

Pass the presigned URL generated in Step 1 as `video_url` to the model for video understanding.

Sample code:

```Python
import os
from arkruntime import Ark

client = Ark(
    api_key=os.getenv("ARK_API_KEY"),
    base_url="https://ark.ap-southeast.bytepluses.com/api/v3",
)
# Replace this value with the presigned URL generated in Step 1
video_url = "https://<YOUR_PRIVATE_BUCKET>.tos-ap-southeast-1.ibytepluses.com/path/to/object.mp4?...signature..."
resp = client.chat.completions.create(
    # Replace with Model ID
    model="dola-seed-2-1-turbo-260628",
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": "Please understand this video and output: 1. Main content 2. Key people or objects 3. Key actions 4. Scene changes 5. A brief summary"
                },
                {
                    "type": "video_url",
                    "video_url": {
                        "url": video_url
                    }
                }
            ],
        }
    ],
)

print(resp.choices[0].message.content)
```

* Replace the Model ID as needed. For details about Model IDs, see [Model list](model-list.md).

## FAQ

### ModelArk cannot read the input file

Check the following items first:

1. Whether the TOS bucket and ModelArk service are in the same region.

2. Whether the correct internal TOS endpoint is used for that region.

3. Whether the presigned URL has expired.

4. Whether the object exists, and whether the object key is exactly the same as the value used when the URL was signed.

5. Whether the URL was truncated, repeatedly encoded, or lost query parameters during transmission.

6. Whether the selected model supports the current input type.
