## Secret Management and S3 Access

### Overview

Access credentials for the S3 object storage are not stored in application configuration or source code. Instead, they are managed centrally in **HashiCorp Vault** and loaded into the application at runtime as environment variables.

This approach ensures that:
- Credentials are stored in a single, auditable location.
- No secrets are committed to source control.
- Rotating credentials only requires updating Vault — not redeploying applications.
- And, most importantly, you don't rely on temporary S3 access credentials.

At start-up you get S3 credentials from EDITO stored in environment variables:
- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY
- AWS_SESSION_TOKEN

But the are temporary credentials. They only give access for 24 hours!!

And the EDITO services run much longer.
### long term credentials
There is the possibility to refresh these credentials, but that doesn't realy work because you need a personal EDITO account to refresh them. And what happens when that person isn't part of the project anymore? After discussions with EDITO support we came to the conclusion that we need S3 credentials that give access indefinitely, and aren't tied to a single person. 

### EDITO Help

You can find help files in https://help.edito.eu/en/

---

### Step 0: Ensuring you have long term S3 Credentials
Go to [minio console](https://minio-console.dive.edito.eu/access-keys) and check if you have access keys.
Use SSO.
<img width="356" height="295" alt="image" src="https://github.com/user-attachments/assets/10753cd9-a26d-44cb-bc86-54ce223247bb" />

If not, you have to make them. They are tied to the namespace you are in! That can be your personal account (<user>-personal-project), or 'project-surimi'.

<img width="1907" height="448" alt="image" src="https://github.com/user-attachments/assets/498e663a-ff34-4194-9603-d0c7fa58ae16" />




### Step 1: Connecting to Vault

Each application is configured with the following Vault connection settings, typically provided via environment variables or a local `.env` file:

| Variable | Description | Value |
|---|---|---|
| `VAULT_ADDR` | URL of the Vault server | https://vault.dive.edito.eu/ |
| `VAULT_TOKEN` | Token used to authenticate with Vault | **Provided by EDITO during start-up of the Service** |
| `VAULT_MOUNT` | KV secrets engine mount point | secret-kv |
| `VAULT_TOP_DIR` | Top-level path prefix within the secrets engine | user name (like `rikkert`) |
| `VAULT_RELATIVE_PATH` | Relative path to the specific secret | s3-credentials |

Authentication to Vault is **token-based**. The token is supplied at deployment time (e.g. via the container orchestration platform or a `.env` file).

The secret is read from the **KV v2** secrets engine at the path:

{VAULT_TOP_DIR}/{VAULT_RELATIVE_PATH}


---

### Step 2: S3 Credentials from Vault

The secret stored in Vault contains the following key-value pairs, which are loaded as environment variables:

| Variable | Description |
|---|---|
| `AWS_ACCESS_KEY_ID` | Access key ID for S3 authentication |
| `AWS_SECRET_ACCESS_KEY` | Secret access key for S3 authentication |

These are credentials that are made in the [minio console](https://minio-console.dive.edito.eu/access-keys) that have indefinitely access.

The following values are passed from the Helm chart during start up:
| Variable | Description |
|---|---|
| `AWS_BUCKET_NAME` | Name of the S3 bucket |
| `AWS_DEFAULT_REGION` | Region of the S3 bucket |
| `AWS_S3_ENDPOINT` | Custom endpoint URL (supports S3-compatible storage, e.g. MinIO, Ceph) |


The `AWS_SESSION_TOKEN` is not needed, because it's not a temporary credential!!

---

### Step 3: Accessing S3

Once the credentials are available as environment variables, any application can construct an S3 client using the standard AWS SDK (boto3 in Python, AWS SDK in other languages). The client connects to the configured endpoint using the provided credentials.

The `AWS_S3_ENDPOINT` variable allows the same credential flow to work with both **AWS S3** and **S3-compatible object storage** (such as MinIO or Ceph).

---

### Summary Flow

Vault connection settings (VAULT_* vars)
1. Application authenticates to Vault using VAULT_TOKEN
1. AWS_* credentials fetched from Vault KV store
1. Credentials injected as environment variables
1. S3 client constructed using AWS_* vars
1. Application reads/writes to S3 bucket