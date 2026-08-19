# Amazon S3 AccessDenied Policy ARN Demo

A small, disposable AWS CLI lab demonstrating how Amazon S3 can identify the specific IAM policy responsible for a supported explicit `Deny`.

This is the command set used for the CTRL+CHAOS video demo.

## What this lab does

```text
IAM demo user
      |
      | CtrlChaosS3Read
      v
S3 GetObject succeeds
      |
      | attach CtrlChaosS3ExplicitDeny
      v
S3 GetObject returns AccessDenied
      |
      v
Error points to the denying policy ARN
      |
      | detach deny
      v
S3 GetObject succeeds again
```

## Prerequisites

- AWS CLI v2
- Bash, Linux, macOS, or WSL
- `jq`
- An AWS CLI profile/identity with permission to create and remove:
  - IAM users
  - IAM managed policies
  - IAM access keys
  - S3 buckets and objects

> **Security:** Never commit AWS access keys, secret keys, credentials files, or real secrets to GitHub.
>
> This demo creates a temporary IAM user and access key. Delete them when you are finished.

---

## 1. Set demo variables

```bash
export REGION="us-west-2"

export ACCOUNT_ID=$(aws sts get-caller-identity \
  --query Account \
  --output text)

export DEMO_USER="ctrlchaos-s3-demo"
export DEMO_PROFILE="ctrlchaos-s3-demo"

export ALLOW_POLICY_NAME="CtrlChaosS3Read"
export DENY_POLICY_NAME="CtrlChaosS3ExplicitDeny"

export BUCKET="ctrlchaos-s3-deny-${ACCOUNT_ID}-$(date +%s)"

export ALLOW_POLICY_ARN="arn:aws:iam::${ACCOUNT_ID}:policy/${ALLOW_POLICY_NAME}"
export DENY_POLICY_ARN="arn:aws:iam::${ACCOUNT_ID}:policy/${DENY_POLICY_NAME}"
```

Verify the values:

```bash
echo "$REGION"
echo "$ACCOUNT_ID"
echo "$DEMO_USER"
echo "$BUCKET"
echo "$ALLOW_POLICY_ARN"
echo "$DENY_POLICY_ARN"
```

Verify the AWS identity you are using to build the lab:

```bash
aws sts get-caller-identity
```

---

## 2. Create the S3 bucket

For regions other than `us-east-1`:

```bash
aws s3api create-bucket \
  --bucket "$BUCKET" \
  --region "$REGION" \
  --create-bucket-configuration LocationConstraint="$REGION"
```

If you are using `us-east-1`, use:

```bash
aws s3api create-bucket \
  --bucket "$BUCKET" \
  --region us-east-1
```

---

## 3. Create and upload the test object

Create a tiny local file:

```bash
printf 'CTRL+CHAOS S3 AccessDenied demo\n' > demo.txt
```

Upload it to S3:

```bash
aws s3api put-object \
  --bucket "$BUCKET" \
  --key demo.txt \
  --body demo.txt \
  --region "$REGION"
```

Optional verification:

```bash
aws s3api list-objects-v2 \
  --bucket "$BUCKET" \
  --region "$REGION"
```

---

## 4. Create the disposable IAM user

```bash
aws iam create-user \
  --user-name "$DEMO_USER"
```

Verify:

```bash
aws iam get-user \
  --user-name "$DEMO_USER"
```

The user should have no permissions yet.

---

## 5. Create the S3 Allow policy

Create `allow-policy.json`:

```bash
cat > allow-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowDemoObjectRead",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::${BUCKET}/demo.txt"
    }
  ]
}
EOF
```

Review it:

```bash
cat allow-policy.json
```

Create the customer-managed policy:

```bash
aws iam create-policy \
  --policy-name "$ALLOW_POLICY_NAME" \
  --policy-document file://allow-policy.json
```

Attach it to the demo user:

```bash
aws iam attach-user-policy \
  --user-name "$DEMO_USER" \
  --policy-arn "$ALLOW_POLICY_ARN"
```

Verify:

```bash
aws iam list-attached-user-policies \
  --user-name "$DEMO_USER"
```

---

## 6. Create the explicit Deny policy

Create `deny-policy.json`:

```bash
cat > deny-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ExplicitlyDenyDemoObject",
      "Effect": "Deny",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::${BUCKET}/demo.txt"
    }
  ]
}
EOF
```

Review it:

```bash
cat deny-policy.json
```

Create the customer-managed policy:

```bash
aws iam create-policy \
  --policy-name "$DENY_POLICY_NAME" \
  --policy-document file://deny-policy.json
```

Do **not** attach this policy yet.

Verify that it exists and has no attachments:

```bash
aws iam get-policy \
  --policy-arn "$DENY_POLICY_ARN"
```

---

## 7. Create temporary CLI credentials for the demo user

Create an access key without printing the secret to the terminal:

```bash
CREDS=$(aws iam create-access-key \
  --user-name "$DEMO_USER")
```

Configure a dedicated local AWS CLI profile:

```bash
aws configure set aws_access_key_id \
  "$(echo "$CREDS" | jq -r '.AccessKey.AccessKeyId')" \
  --profile "$DEMO_PROFILE"

aws configure set aws_secret_access_key \
  "$(echo "$CREDS" | jq -r '.AccessKey.SecretAccessKey')" \
  --profile "$DEMO_PROFILE"

aws configure set region "$REGION" \
  --profile "$DEMO_PROFILE"
```

Remove the credentials from the shell variable:

```bash
unset CREDS
```

Verify that the profile is using the demo user:

```bash
aws sts get-caller-identity \
  --profile "$DEMO_PROFILE"
```

The ARN should look like:

```text
arn:aws:iam::<ACCOUNT_ID>:user/ctrlchaos-s3-demo
```

---

# Demo

## 8. Baseline: prove S3 access works

Download the object as the demo user:

```bash
aws s3api get-object \
  --bucket "$BUCKET" \
  --key demo.txt \
  /tmp/demo.txt \
  --profile "$DEMO_PROFILE" \
  --region "$REGION"
```

Read it:

```bash
cat /tmp/demo.txt
```

Expected output:

```text
CTRL+CHAOS S3 AccessDenied demo
```

At this point:

```text
CtrlChaosS3Read
      |
      v
s3:GetObject
      |
      v
SUCCESS
```

---

## 9. Introduce the explicit Deny

Attach the Deny policy:

```bash
aws iam attach-user-policy \
  --user-name "$DEMO_USER" \
  --policy-arn "$DENY_POLICY_ARN"
```

Verify both policies are attached:

```bash
aws iam list-attached-user-policies \
  --user-name "$DEMO_USER"
```

If necessary, wait a few seconds for IAM propagation.

---

## 10. Trigger AccessDenied

Run the exact same request again:

```bash
aws s3api get-object \
  --bucket "$BUCKET" \
  --key demo.txt \
  /tmp/demo.txt \
  --profile "$DEMO_PROFILE" \
  --region "$REGION"
```

The request should now fail with `AccessDenied`.

For a supported explicit-deny case, the diagnostic message can identify the denying policy ARN, similar to:

```text
arn:aws:iam::<ACCOUNT_ID>:policy/CtrlChaosS3ExplicitDeny
```

That policy ARN is the key part of this demo.

---

## 11. Inspect the policy identified by the error

Get the current policy version:

```bash
DENY_VERSION_ID=$(aws iam get-policy \
  --policy-arn "$DENY_POLICY_ARN" \
  --query 'Policy.DefaultVersionId' \
  --output text)
```

Display the policy document:

```bash
aws iam get-policy-version \
  --policy-arn "$DENY_POLICY_ARN" \
  --version-id "$DENY_VERSION_ID" \
  --query 'PolicyVersion.Document' \
  --output json
```

The important part is:

```json
{
  "Effect": "Deny",
  "Action": "s3:GetObject"
}
```

---

## 12. Fix the problem

Detach the explicit Deny policy:

```bash
aws iam detach-user-policy \
  --user-name "$DEMO_USER" \
  --policy-arn "$DENY_POLICY_ARN"
```

Run the original S3 request again:

```bash
aws s3api get-object \
  --bucket "$BUCKET" \
  --key demo.txt \
  /tmp/demo.txt \
  --profile "$DEMO_PROFILE" \
  --region "$REGION"
```

It should succeed again.

```bash
cat /tmp/demo.txt
```

Expected:

```text
CTRL+CHAOS S3 AccessDenied demo
```

---

# Quick reset between recording takes

To return to the working state:

```bash
aws iam detach-user-policy \
  --user-name "$DEMO_USER" \
  --policy-arn "$DENY_POLICY_ARN" 2>/dev/null || true
```

Verify the baseline:

```bash
aws s3api get-object \
  --bucket "$BUCKET" \
  --key demo.txt \
  /tmp/demo.txt \
  --profile "$DEMO_PROFILE" \
  --region "$REGION"
```

To trigger the failure again:

```bash
aws iam attach-user-policy \
  --user-name "$DEMO_USER" \
  --policy-arn "$DENY_POLICY_ARN"
```

Then:

```bash
aws s3api get-object \
  --bucket "$BUCKET" \
  --key demo.txt \
  /tmp/demo.txt \
  --profile "$DEMO_PROFILE" \
  --region "$REGION"
```

---

# Cleanup

Do not leave the temporary IAM user or credentials behind.

## 13. Detach both policies

```bash
aws iam detach-user-policy \
  --user-name "$DEMO_USER" \
  --policy-arn "$DENY_POLICY_ARN" 2>/dev/null || true

aws iam detach-user-policy \
  --user-name "$DEMO_USER" \
  --policy-arn "$ALLOW_POLICY_ARN" 2>/dev/null || true
```

---

## 14. Delete the temporary access key

List access keys:

```bash
aws iam list-access-keys \
  --user-name "$DEMO_USER"
```

Capture the first access key ID:

```bash
ACCESS_KEY_ID=$(aws iam list-access-keys \
  --user-name "$DEMO_USER" \
  --query 'AccessKeyMetadata[0].AccessKeyId' \
  --output text)
```

Delete it:

```bash
if [ "$ACCESS_KEY_ID" != "None" ]; then
  aws iam delete-access-key \
    --user-name "$DEMO_USER" \
    --access-key-id "$ACCESS_KEY_ID"
fi
```

---

## 15. Delete the IAM user

```bash
aws iam delete-user \
  --user-name "$DEMO_USER"
```

---

## 16. Delete non-default managed-policy versions

IAM will not let you delete a managed policy while non-default versions still exist.

This is useful if you modified a policy while testing or recording.

For the Allow policy:

```bash
for VERSION in $(aws iam list-policy-versions \
  --policy-arn "$ALLOW_POLICY_ARN" \
  --query 'Versions[?IsDefaultVersion==`false`].VersionId' \
  --output text); do
  aws iam delete-policy-version \
    --policy-arn "$ALLOW_POLICY_ARN" \
    --version-id "$VERSION"
done
```

For the Deny policy:

```bash
for VERSION in $(aws iam list-policy-versions \
  --policy-arn "$DENY_POLICY_ARN" \
  --query 'Versions[?IsDefaultVersion==`false`].VersionId' \
  --output text); do
  aws iam delete-policy-version \
    --policy-arn "$DENY_POLICY_ARN" \
    --version-id "$VERSION"
done
```

---

## 17. Delete the managed policies

```bash
aws iam delete-policy \
  --policy-arn "$ALLOW_POLICY_ARN"

aws iam delete-policy \
  --policy-arn "$DENY_POLICY_ARN"
```

---

## 18. Delete the S3 object and bucket

Delete the test object:

```bash
aws s3api delete-object \
  --bucket "$BUCKET" \
  --key demo.txt \
  --region "$REGION"
```

Delete the bucket:

```bash
aws s3api delete-bucket \
  --bucket "$BUCKET" \
  --region "$REGION"
```

---

## 19. Remove local demo files

```bash
rm -f \
  demo.txt \
  allow-policy.json \
  deny-policy.json \
  /tmp/demo.txt
```

---

## 20. Remove the local AWS CLI demo profile

Remove the profile credentials:

```bash
aws configure unset aws_access_key_id \
  --profile "$DEMO_PROFILE"

aws configure unset aws_secret_access_key \
  --profile "$DEMO_PROFILE"

aws configure unset region \
  --profile "$DEMO_PROFILE"
```

You can also manually remove the empty profile sections from:

```text
~/.aws/credentials
~/.aws/config
```

---

# Demo flow at a glance

```bash
# 1. Prove it works
aws s3api get-object \
  --bucket "$BUCKET" \
  --key demo.txt \
  /tmp/demo.txt \
  --profile "$DEMO_PROFILE" \
  --region "$REGION"

# 2. Introduce the explicit deny
aws iam attach-user-policy \
  --user-name "$DEMO_USER" \
  --policy-arn "$DENY_POLICY_ARN"

# 3. Run the same request and inspect AccessDenied
aws s3api get-object \
  --bucket "$BUCKET" \
  --key demo.txt \
  /tmp/demo.txt \
  --profile "$DEMO_PROFILE" \
  --region "$REGION"

# 4. Inspect the policy S3 identified
DENY_VERSION_ID=$(aws iam get-policy \
  --policy-arn "$DENY_POLICY_ARN" \
  --query 'Policy.DefaultVersionId' \
  --output text)

aws iam get-policy-version \
  --policy-arn "$DENY_POLICY_ARN" \
  --version-id "$DENY_VERSION_ID" \
  --query 'PolicyVersion.Document' \
  --output json

# 5. Remove the deny
aws iam detach-user-policy \
  --user-name "$DEMO_USER" \
  --policy-arn "$DENY_POLICY_ARN"

# 6. Prove access works again
aws s3api get-object \
  --bucket "$BUCKET" \
  --key demo.txt \
  /tmp/demo.txt \
  --profile "$DEMO_PROFILE" \
  --region "$REGION"
```

---

## Notes

- Use `s3api get-object` for this demo so the S3 error response is visible.
- Keep the Allow and Deny policies narrowly scoped to the single demo object.
- Use a disposable IAM user and delete it after testing.
- Do not use your root account for this lab.
- Do not commit anything under `~/.aws/` to GitHub.
- Do not record or publish access keys or secret access keys.

---

Created for the CTRL+CHAOS S3 AccessDenied demo.
