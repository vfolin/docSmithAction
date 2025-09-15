# docSmithAction

This GitHub Action automates the process of exporting selected code and documentation files from your repository to an AWS S3 bucket. 
It also generates and uploads the repository structure, commit history, and the diff of the latest commit as artifacts and to S3. 
This is useful for tracking changes, backing up important files, and integrating with external systems that require up-to-date repository data.

You have to set up an AWS S3 bucket and provide the necessary credentials as GitHub secrets to use this action.

To get credentials, you can follow the [AWS documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html) and create an IAM user with permissions to access the S3 bucket.
You have to create two Secrets in AWS Secrets Manager:
- `AWS_ACCESS_KEY_ID`: Your AWS Access Key ID
- `AWS_SECRET_ACCESS_KEY`: Your AWS Secret Access Key

Then you can add these secrets to your GitHub repository settings under "Secrets and variables" -> "Actions".

## Usage
To use this action, you need to create a workflow file in your repository. Below is an example of how to set up the workflow to export changes to an S3 bucket.

```yaml
name: Use Export Changes

on:
  push:
    branches:
      - main
    paths-ignore:
      - '.github/workflows/**'
  pull_request:
    branches:
      - main
  workflow_dispatch:

jobs:
  call-export:
    uses: vfolin/docSmithAction/.github/workflows/export_changes.yml@main
    with:
      bucket_name: <YOUR_BUCKET_NAME>
      aws_region: <YOUR_AWS_REGION>
      include_code: 'folder1/,folder2/, file1.py, file2.py'
      include_documentation: 'folder3/, *.md'
    secrets:
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```
