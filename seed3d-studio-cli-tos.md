# TOS file upload

TOS commands query the current account's object storage buckets and upload local files to existing buckets, using the login state from `s3dcli auth login`. Uploaded objects do not automatically become Studio platform assets. Generation input must still meet the format requirements in the [generation and assets guide](seed3d-studio-cli-generation-and-assets.md).

## tos bucket list

Query candidate storage buckets for the current account, optionally filtering by region or name prefix.

```Bash
s3dcli tos bucket list
s3dcli tos bucket list --region ap-southeast-1 --prefix demo
```

|Parameter |Type |Description |
|---|---|---|
|`--region` |string |Optional. Filters by bucket region; returns all regions by default |
|`--prefix` |string |Optional. Filters by bucket name prefix |

The result includes `account_id`, `count`, `buckets`, and `request_id`. Bucket records include `name`, `region`, `project` (if available), creation time, and `upload_permission: "unknown"`. Filtering is performed locally.

This command requires the `tos:ListBuckets` permission and does not support `--dry-run`. Being able to list a bucket does not mean you have upload permission. A listing failure does not mean you cannot upload to a known bucket.

## tos upload

Upload one local file to a specified existing bucket. The region must match the target bucket. Explicitly specifying it for each upload is recommended.

```Bash
# View the upload plan first
s3dcli tos upload ./model.glb --bucket <BUCKET_NAME> --region ap-southeast-1 --key models/model.glb --dry-run

# Perform the upload
s3dcli tos upload ./model.glb --bucket <BUCKET_NAME> --region ap-southeast-1 --key models/model.glb
```

Replace `<BUCKET_NAME>` with the actual name of a bucket you have permission to write to.

|Parameter |Type |Description |
|---|---|---|
|`FILE` |Positional argument |Required. One local regular file, up to 5 GiB |
|`--bucket` |string |Required. The name of an existing bucket |
|`--region` |string |The bucket's region; defaults to `cn-beijing`, or `ap-southeast-1` for the BytePlus site. Other regions must be specified explicitly |
|`--key` |string |Object name; defaults to the local filename |
|`--content-type` |string |MIME type; inferred from the extension by default, or `application/octet-stream` if it cannot be inferred |
|`--overwrite` |boolean |Defaults to `false`; specifying it allows replacement of an object with the same name |
|`--dry-run` |boolean |Outputs only the local upload plan, without logging in, making network requests, or writing files |

A successful upload returns `uri` (`tos://<BUCKET_NAME>/<OBJECT_KEY>`), `etag`, `request_id`, and `size`. `uri` is an object identifier, not a public download link.

The preview does not check whether the file exists or whether you have upload permission. TOS checks permissions during the actual upload. Overwriting is rejected by default. The command does not automatically create buckets or change ACLs. Recursive directory uploads and resumable multipart uploads are not currently supported.
