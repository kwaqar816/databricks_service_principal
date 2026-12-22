# Authenticate Azure Databricks to ADLS Gen2 with a Service Principal

This guide shows how to let an **Azure Databricks** notebook read and write data in **Azure Data Lake Storage Gen2 (ADLS Gen2)** using a **service principal** and OAuth 2.0.

A service principal is an identity for an application. Instead of signing in as a person, Databricks signs in as this app registration and gets only the permissions you give it.

---

## Table of contents

1. [Prerequisites](#prerequisites)
2. [Step 1: Register an app (create the service principal)](#step-1-register-an-app-create-the-service-principal)
3. [Step 2: Create a client secret](#step-2-create-a-client-secret)
4. [Step 3: Give the service principal access to the storage account](#step-3-give-the-service-principal-access-to-the-storage-account)
5. [Step 4: Configure Spark in Databricks](#step-4-configure-spark-in-databricks)
6. [Step 5: Test the connection](#step-5-test-the-connection)
7. [Keep your secrets out of notebooks](#keep-your-secrets-out-of-notebooks)
8. [Troubleshooting](#troubleshooting)
9. [References](#references)

---

## Prerequisites

- An Azure subscription with permission to create app registrations in **Microsoft Entra ID**.
- An **ADLS Gen2** storage account (a storage account with *hierarchical namespace* enabled) and at least one container.
- An **Azure Databricks** workspace with a running cluster.
- Permission to assign roles on the storage account (for example *Owner* or *User Access Administrator*).

Example names used in this guide:

| Item | Example value |
| --- | --- |
| Service principal (app registration) | `waqaractivedirectory` |
| Storage account | `waqardatalake` |

Replace them with your own names.

---

## Step 1: Register an app (create the service principal)

1. In the Azure portal, open **Microsoft Entra ID** (formerly *Azure Active Directory*).
2. Under **Manage**, select **App registrations**.
3. Select **New registration**, enter a name (for example `waqaractivedirectory`) and select **Register**.
   This app registration is your service principal.
4. On the app's **Overview** page, under **Essentials**, copy these two values:

   | Value | Used as |
   | --- | --- |
   | **Application (client) ID** | `client_id` |
   | **Directory (tenant) ID** | `tenant_id` |

> **Note:** The client ID and tenant ID identify the app; they are not passwords. The password is the client secret you create next.

---

## Step 2: Create a client secret

1. Open your app registration and select **Certificates & secrets** in the left menu.
2. Select **New client secret**, add a description, choose an expiry period and select **Add**.
3. Copy the secret's **Value** straight away.

> **Important:** Copy the **Value**, not the **Secret ID**. Azure shows the value only once; after you leave the page you cannot see it again and must create a new secret.

---

## Step 3: Give the service principal access to the storage account

Without this step, authentication succeeds but every read or write fails with a permissions error.

1. Open the storage account that holds your containers (for example `waqardatalake`).
2. Select **Access Control (IAM)** → **Add** → **Add role assignment**.
3. Choose the role **Storage Blob Data Contributor** and select **Next**.
4. For **Assign access to**, choose **User, group, or service principal**.
5. Select **+ Select members**, search for your service principal (for example `waqaractivedirectory`), select it and confirm.
6. Select **Review + assign**.

> Role assignments can take a few minutes to take effect.

---

## Step 4: Configure Spark in Databricks

In a Databricks notebook, set the three values from steps 1 and 2:

```python
client_id     = "<application-client-id>"
tenant_id     = "<directory-tenant-id>"
client_secret = "<client-secret-value>"

storage_account = "waqardatalake"   # your storage account name
```

Then tell Spark to use OAuth with this service principal for that storage account:

```python
spark.conf.set(f"fs.azure.account.auth.type.{storage_account}.dfs.core.windows.net", "OAuth")
spark.conf.set(f"fs.azure.account.oauth.provider.type.{storage_account}.dfs.core.windows.net",
               "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider")
spark.conf.set(f"fs.azure.account.oauth2.client.id.{storage_account}.dfs.core.windows.net", client_id)
spark.conf.set(f"fs.azure.account.oauth2.client.secret.{storage_account}.dfs.core.windows.net", client_secret)
spark.conf.set(f"fs.azure.account.oauth2.client.endpoint.{storage_account}.dfs.core.windows.net",
               f"https://login.microsoftonline.com/{tenant_id}/oauth2/token")
```

---

## Step 5: Test the connection

List the files in a container using the `abfss://` path:

```python
container = "<container-name>"

display(dbutils.fs.ls(f"abfss://{container}@{storage_account}.dfs.core.windows.net/"))
```

Read a file:

```python
df = spark.read.csv(
    f"abfss://{container}@{storage_account}.dfs.core.windows.net/<path>/<file>.csv",
    header=True,
)
display(df)
```

If you see your files, the service principal is working.

---

## Keep your secrets out of notebooks

Hard-coding `client_secret` in a notebook is fine for a quick test, but **never commit it to GitHub**. Store it in a Databricks secret scope (optionally backed by Azure Key Vault) and read it at run time:

```python
client_id     = dbutils.secrets.get(scope="<scope-name>", key="sp-client-id")
tenant_id     = dbutils.secrets.get(scope="<scope-name>", key="sp-tenant-id")
client_secret = dbutils.secrets.get(scope="<scope-name>", key="sp-client-secret")
```

Databricks hides secret values in notebook output as `[REDACTED]`.

If a secret is ever exposed, delete it under **Certificates & secrets** and create a new one.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `403 AuthorizationPermissionMismatch` | The role is missing or hasn't taken effect yet | Check step 3 and wait a few minutes |
| `401` / `AADSTS7000215: Invalid client secret` | You copied the **Secret ID** instead of the **Value**, or the secret expired | Create a new secret and copy its **Value** |
| `AADSTS700016: Application not found` | Wrong client ID or tenant ID | Copy both again from the app's **Overview** page |
| `Configuration property ... not found` | Storage account name in the config keys doesn't match the `abfss://` path | Use the same account name in both |

---

## References

- [Microsoft Learn: Access ADLS Gen2 or Blob Storage using OAuth 2.0 with an Azure service principal](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage#--access-azure-data-lake-storage-gen2-or-blob-storage-using-oauth-20-with-an-azure-service-principal)
- [Microsoft Learn: Register an application in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app)
- [Databricks: Secret management](https://docs.databricks.com/en/security/secrets/index.html)
