## Shared Data Storage (AWS S3)

Our Parquet datasets are stored in a shared AWS S3 bucket:

```text
s3://calpoly-tableau-data-542885031924-us-east-2-an/
```

Each dataset is stored as a `.parquet` file at the root of the bucket. Files can be accessed through Python, the AWS CLI, or Tableau.

### Connecting to Tableau
*This only works in Tableau Desktop, not Tableau Public! You can still download and use for free, just make sure you have the right one.*

1. On the left bar under connect, click more
2. Choose Amazon S3
3. Input credentials (see slack)
4. Done! All data in the bucket should be visible

### Uploading Data

#### AWS CLI (recommended):

Upload:
```bash
aws s3 cp student-earnings-with-buckets.parquet s3://calpoly-tableau-data-542885031924-us-east-2-an/student-earnings-with-buckets.parquet
aws s3 cp golden_uc_2013-2024.parquet s3://calpoly-tableau-data-542885031924-us-east-2-an/golden_uc_2013-2024.parquet  
aws s3 cp golden_csu_2013-2024.parquet s3://calpoly-tableau-data-542885031924-us-east-2-an/golden_csu_2013-2024.parquet

```

Verify:
```
aws s3api head-object \                                                                                                
  --bucket calpoly-tableau-data-542885031924-us-east-2-an \
  --key golden_csu_2013-2024.parquet
```

#### Python:

The following code exists as a notebook at `data-pipline/upload_parquets_to_s3.ipynb`. You will need to set your env variables, see slack for credentials!

```
s3 = boto3.client("s3")
BUCKET = os.environ["S3_BUCKET_NAME"]

def upload_parquet(path, key=None):
    """Upload a local Parquet file to S3."""
    path = Path(path)
    if path.suffix != ".parquet":
        raise ValueError(f"Expected a .parquet file, got {path.name}")

    key = key or path.name
    s3.upload_file(str(path), BUCKET, key)
    print(f"Uploaded: s3://{BUCKET}/{key}")


# Upload an existing Parquet file
upload_parquet("data/graduate_earnings.parquet")
```

### Important Notes

- Uploading to an existing filename **replaces the current dataset**.
- Keep filenames consistent so Tableau connections continue working.
- Never commit AWS credentials to Git or share them publicly.
- Changes in S3 may require refreshing Tableau's data source or extract.
