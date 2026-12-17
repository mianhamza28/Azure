# Azure Functions: Save and Compress Images with Blob Storage (Node.js)

A complete hands-on guide, from creating the Storage Account to testing the final APIs. You will build two serverless HTTP APIs on Azure:

- **`save_image`**: receives an image and saves it in both the `source` and `destination` containers.
- **`compress_image`**: reads an image from `source`, compresses it, and saves it in `destination` as `compressed-<name>.jpg`.

---

## Why We Use This in Real Time

| Real-world need | How this pattern helps |
|---|---|
| Profile pictures, product photos, user uploads | Every upload is stored safely in cloud storage |
| Fast websites and mobile apps | Smaller images load faster and use less bandwidth |
| Lower cloud cost | Compressed images use less storage and less data transfer |
| Keeping originals | `source` holds the untouched original, `destination` holds the processed copy |
| No server management | Azure Functions is serverless: you write code, Azure runs it and scales it |
| Pay only for use | On the Consumption plan you are billed per execution |

**Why HTTP triggers?** They are the easiest to test (just `curl`), they work on every hosting plan, and they avoid the extra Event Grid setup that Blob triggers need on some plans.

---

## Architecture

```
Image ──> save_image ──> source container
                     └─> destination container

source container ──> compress_image ──> destination container (compressed-<name>.jpg)
```

---

## What You Need Before Starting

- An Azure subscription (a Free trial works, see the notes in Step 4).
- Access to the **Azure Portal** and **Azure Cloud Shell (Bash)**. Nothing needs to be installed on your PC.

> ⚠️ Replace every example name in this guide (`HM-Function-Lab`, `hamzaimgstore123`, `Hm-app`) with your own. Never post your connection string or account key publicly.

---

## Step 1: Create the Storage Account

**Why:** The Storage Account holds the two blob containers where the images live.

Azure Portal → **Storage accounts → Create**

| Setting | Value |
|---|---|
| Resource group | Create a new one, for example `HM-Function-Lab` |
| Storage account name | Unique, lowercase letters and numbers only, for example `hamzaimgstore123` |
| Region | East US (any region allowed for your subscription) |
| Primary service | **Azure Blob Storage or Azure Data Lake Storage Gen 2** |
| Performance | Standard |
| Redundancy | **Locally-redundant storage (LRS)**: cheapest, and a second-region copy is not needed for a lab |

Leave everything else on default. Important defaults to keep:

- **Allow storage account key access: Enabled** (required, because we use a connection string).
- **Blob anonymous access: Disabled** (images stay private).
- **Hierarchical namespace: Disabled**.

Click **Review + create → Create**, then **Go to resource** when the deployment completes.

✅ **Double check:** The storage account opens and its name matches what you typed. If the name is "already taken", add a number at the end, for example `hamzaimgstore456`.

---

## Step 2: Create the Containers

**Why:** `source` keeps the original images, `destination` keeps the saved and compressed copies.

Storage account → **Data storage → Containers → + Add container**

1. Name: `source`, Anonymous access level: **Private** (cannot be changed because anonymous access is disabled). Click **Create**.
2. Click **+ Add container** again. Name: `destination`. Click **Create**.

> `$logs` is a system container created by Azure. Ignore it.

✅ **Double check:** The list shows `source` and `destination` in small letters, spelled exactly like this (the code uses these names).

---

## Step 3: Copy the Storage Connection String

**Why:** The function code needs this string to connect to the storage account.

Storage account → **Security + networking → Access keys**

1. Under **key1**, next to **Connection string**, click **Show**.
2. Click the copy icon and paste it into Notepad.

It must be copied **completely**, from `DefaultEndpointsProtocol=...` to `...EndpointSuffix=core.windows.net`, in a single line with no spaces or line breaks. Do not copy only the **Key**, and do not use key2.

✅ **Double check:** The text starts with `DefaultEndpointsProtocol=https;`, contains `AccountName=<your storage account name>;` and ends with `EndpointSuffix=core.windows.net`.

---

## Step 4: Create the Function App

**Why:** The Function App is the serverless host that runs your two functions.

Azure Portal → **Function App → Create** → choose hosting option **Consumption** → **Select**

| Setting | Value |
|---|---|
| Subscription | Your subscription |
| Resource Group | `HM-Function-Lab` (same group as the storage account) |
| Function App name | Unique name, for example `Hm-app` (note it down, it is needed for deployment) |
| Secure unique default hostname | Enabled |
| Runtime stack | **Node.js 24 LTS** |
| Region | **West US 3** (see the quota note below) |
| Hosting options and plans | Consumption (Windows) |
| Operating System | Windows (fixed for this plan) |
| SKU | Dynamic |
| Application Insights | Enabled (shows logs and errors for debugging) |
| Deployment | Basic authentication Disabled, Continuous deployment Not enabled |
| Host storage (`AzureWebJobsStorage`) | Created automatically by Azure |

Click **Review + create → Create**. When the deployment completes, click **Go to resource**.

> **Region note:** On a Free trial subscription, some regions (for example East US) have an App Service quota of 0 and the creation fails. Choose another region such as West US 3, Central US or West US 2. The Function App can be in a different region from the storage account.

> **Plan note:** Flex Consumption is not supported on Free trial subscriptions, so use **Consumption**. Python is not available on Consumption (Windows), which is why this guide uses Node.js.

✅ **Double check:** The Function App **Overview** page shows **Status: Running**, the correct Resource Group, and the **Default domain** (this is your hostname).

---

## Step 5: App Settings (After the Function App Is Created)

**Why:** The function code reads the storage connection string from an environment variable instead of hard-coding it. This keeps secrets out of the code, and you can change them later without redeploying.

Function App → **Settings → Environment variables → App settings → + Add**

| Name | Value | Purpose |
|---|---|---|
| `STORAGE_CONNECTION_STRING` | Full connection string of the storage account that has `source` and `destination` (from Step 3) | Used by **our code** to read and write images |
| `AzureWebJobsStorage` | Connection string of a storage account | Used by the **Functions runtime** itself (internal state, locks, keys). Required for publishing |
| `FUNCTIONS_WORKER_RUNTIME` | `node` | Tells Azure which language runtime to load. Usually already present, add it only if missing |

For each setting:

1. Enter the Name and Value.
2. Leave **Deployment slot setting** unchecked (it is only needed when you use multiple deployment slots).
3. Click **Apply** in the panel.
4. Back on the settings list, click **Apply → Confirm**. The app restarts.

> In this lab, the Function App's own host storage account was missing, so `AzureWebJobsStorage` was pointed to the same storage account used for the images. This is fine for a lab. In production, keep a separate storage account for the Functions runtime.

> Do **not** edit `AzureWebJobsSecretStorage`. It is created and managed by Azure. If you changed it by mistake, restore the original value or delete it so Azure falls back to its default.

✅ **Double check:** The list shows `STORAGE_CONNECTION_STRING`, `AzureWebJobsStorage`, and `FUNCTIONS_WORKER_RUNTIME` (spelling and capital letters exact). The **Apply** button is grey, which means everything is saved.

---

## Step 6: Create the Project in Cloud Shell

**Why:** The project folder holds the Functions configuration (`host.json`, `package.json`) and your code. Publishing only works from inside this folder.

Open Cloud Shell: click the `>_` icon in the top bar of the Azure Portal and choose **Bash**. The first time, if it asks to create storage, create it.

```bash
mkdir imgfunc && cd imgfunc
func init . --worker-runtime node --language javascript --model V4
npm install @azure/storage-blob jimp@0.22.12
```

| Command | What it does |
|---|---|
| `mkdir imgfunc && cd imgfunc` | Creates the project folder and enters it |
| `func init ...` | Creates a Node.js (JavaScript, programming model V4) Functions project |
| `npm install @azure/storage-blob` | SDK to read and write blobs in Storage |
| `npm install jimp@0.22.12` | Image processing library. It is pure JavaScript, so it deploys cleanly on a Windows plan without native-library problems |

> The `npm warn deprecated` message and `4 moderate severity vulnerabilities` are safe to ignore in this lab. **Do not run `npm audit fix --force`**, it can break the `jimp` version.

✅ **Double check:** Your prompt shows `~/imgfunc`, and `ls` shows `host.json`, `package.json` and a `src` folder.

---

## Step 7: Function 1: `save_image`

**Why:** This is the upload API. It accepts raw image bytes through `POST` and stores them in both containers: `source` keeps the original, `destination` holds the final copy.

```bash
cat > src/functions/saveImage.js << 'EOF'
const { app } = require('@azure/functions');
const { BlobServiceClient } = require('@azure/storage-blob');

app.http('save_image', {
  methods: ['POST'],
  authLevel: 'anonymous',
  handler: async (request, context) => {
    const name = request.query.get('name');
    if (!name) return { status: 400, body: 'Provide ?name=photo.jpg in the URL' };

    const data = Buffer.from(await request.arrayBuffer());
    if (data.length === 0) return { status: 400, body: 'Image body is empty' };

    const svc = BlobServiceClient.fromConnectionString(process.env.STORAGE_CONNECTION_STRING);
    const contentType = request.headers.get('content-type') || 'application/octet-stream';

    for (const container of ['source', 'destination']) {
      await svc.getContainerClient(container).getBlockBlobClient(name)
        .uploadData(data, { blobHTTPHeaders: { blobContentType: contentType } });
    }
    return { status: 200, jsonBody: { message: 'Saved in source and destination', file: name, size: data.length } };
  }
});
EOF
```

**How it works:**

1. Reads the file name from `?name=`.
2. Reads the request body as image bytes and rejects empty uploads.
3. Connects to Storage using `STORAGE_CONNECTION_STRING`.
4. Uploads the same bytes to `source` and `destination`, keeping the original content type.

> `authLevel: 'anonymous'` is used only to keep testing simple. In production, use function keys or Microsoft Entra ID authentication.

---

## Step 8: Function 2: `compress_image`

**Why:** This is the processing API. It downloads the original from `source`, shrinks it, and writes the compressed version to `destination`, so the original is never touched.

```bash
cat > src/functions/compressImage.js << 'EOF'
const { app } = require('@azure/functions');
const { BlobServiceClient } = require('@azure/storage-blob');
const Jimp = require('jimp');

app.http('compress_image', {
  methods: ['POST', 'GET'],
  authLevel: 'anonymous',
  handler: async (request, context) => {
    const name = request.query.get('name');
    if (!name) return { status: 400, body: 'Provide ?name=photo.jpg in the URL' };

    const svc = BlobServiceClient.fromConnectionString(process.env.STORAGE_CONNECTION_STRING);
    const srcBlob = svc.getContainerClient('source').getBlockBlobClient(name);
    if (!(await srcBlob.exists())) return { status: 404, body: 'File not found in source container' };

    const original = await srcBlob.downloadToBuffer();
    const img = await Jimp.read(original);
    if (img.bitmap.width > 1280) img.resize(1280, Jimp.AUTO);
    const compressed = await img.quality(60).getBufferAsync(Jimp.MIME_JPEG);

    const outName = 'compressed-' + name.replace(/\.[^.]+$/, '') + '.jpg';
    await svc.getContainerClient('destination').getBlockBlobClient(outName)
      .uploadData(compressed, { blobHTTPHeaders: { blobContentType: 'image/jpeg' } });

    return { status: 200, jsonBody: { message: 'Compressed', file: outName, originalSize: original.length, compressedSize: compressed.length } };
  }
});
EOF
```

**How it works:**

1. Checks that the file exists in `source` (returns `404` if not).
2. Downloads it into memory.
3. If the width is above 1280 px, resizes it to 1280 px (height adjusts automatically).
4. Re-encodes it as JPEG at quality 60.
5. Saves it to `destination` as `compressed-<name>.jpg` and returns the original and compressed sizes.

Check that both files exist:

```bash
ls src/functions
```

✅ **Double check:** The output shows `compressImage.js` and `saveImage.js`.

---

## Step 9: Deploy

**Why:** This uploads your code to the Function App so it runs in the cloud.

Run it **inside** the project folder:

```bash
cd ~/imgfunc
func azure functionapp publish <your-function-app-name>
```

Example: `func azure functionapp publish Hm-app`

Expected output at the end:

```
Functions in Hm-app:
    compress_image - [httpTrigger]
        Invoke url: https://<hostname>/api/compress_image

    save_image - [httpTrigger]
        Invoke url: https://<hostname>/api/save_image
```

Copy both **Invoke URLs**. The hostname is also in Function App → **Overview → Default domain**.

✅ **Double check:** Function App → **Functions** lists `save_image` and `compress_image`.

---

## Step 10: Test

### 10.1 Get a test image

Download a sample image directly in Cloud Shell:

```bash
curl -L -o ~/test.jpg "https://picsum.photos/1600/1200"
ls -lh ~/test.jpg
```

(Alternative: Cloud Shell toolbar → **Manage files → Upload**.)

### 10.2 Save the image

```bash
curl -X POST -H "Content-Type: image/jpeg" --data-binary @$HOME/test.jpg "https://<hostname>/api/save_image?name=test.jpg"
```

Expected:

```json
{"message":"Saved in source and destination","file":"test.jpg","size":31088}
```

### 10.3 Compress the image

```bash
curl "https://<hostname>/api/compress_image?name=test.jpg"
```

Expected:

```json
{"message":"Compressed","file":"compressed-test.jpg","originalSize":31088,"compressedSize":...}
```

The first request can take 10 to 20 seconds (cold start). This is normal.

### 10.4 Test with a larger image (to see real compression)

```bash
curl -L -o ~/big.jpg "https://picsum.photos/4000/3000?random=1"
curl -X POST -H "Content-Type: image/jpeg" --data-binary @$HOME/big.jpg "https://<hostname>/api/save_image?name=big.jpg"
curl "https://<hostname>/api/compress_image?name=big.jpg"
```

The image is resized to 1280 px width, so `compressedSize` should be much smaller than `originalSize`.

✅ **Double check** (Storage account → Containers):

| Container | Files |
|---|---|
| `source` | `test.jpg`, `big.jpg` |
| `destination` | `test.jpg`, `compressed-test.jpg`, `big.jpg`, `compressed-big.jpg` |

---

## Step 11: Security Cleanup

If your connection string or account key was shared anywhere (chat, screenshot, post), rotate it:

1. Storage account → **Access keys → Rotate key** (for `key1`).
2. Copy the new connection string.
3. Update `STORAGE_CONNECTION_STRING` and `AzureWebJobsStorage` in Function App → Environment variables, then **Apply → Confirm**.

When the lab is finished, delete the resource group (for example `HM-Function-Lab`) to remove all resources and avoid charges.

---

## Errors and Solutions

| # | Error / Problem | Cause | Solution |
|---|---|---|---|
| 1 | `Free trial subscription is not supported for Flex Consumption` | Flex Consumption is not available on Free trial subscriptions | Choose **Consumption** as the hosting option (Step 4) |
| 2 | `Operation cannot be completed without additional quota` / `SubscriptionIsOverQuotaForSku` (`Current Limit: 0`) while creating the Function App | The chosen region has no available quota | Pick another region (for example West US 3, Central US or West US 2) and create the app again |
| 3 | Python is missing from the Runtime stack list | Consumption (Windows) does not support Python | Use Node.js (this guide), or use a Linux plan if you need Python |
| 4 | Storage account name shows "already taken" | Storage account names are global and must be unique | Add a number or change the name, for example `hamzaimgstore456` |
| 5 | `Can't determine project language from files...` and `Worker runtime cannot be 'None'` when running publish | Command was run in the home folder (`~`), where no project exists | `cd ~/imgfunc` and run `func azure functionapp publish <app-name>` again. If the folder is missing, repeat Step 6 to Step 8 |
| 6 | `Function App '<name>' is missing host storage configuration. Provide either 'AzureWebJobsStorage'...` | The `AzureWebJobsStorage` app setting does not exist | Add `AzureWebJobsStorage` with a valid storage connection string (Step 5), Apply → Confirm, then publish again |
| 7 | `npm warn deprecated` and `4 moderate severity vulnerabilities` after `npm install` | Warnings from dependencies | Ignore in this lab. Do not run `npm audit fix --force` |
| 8 | `curl: Failed to open test.jpg` / `error encountered when reading a file` | The image file is not in the current folder, or was never uploaded | Run `ls ~` to check. Download one with `curl -L -o ~/test.jpg "https://picsum.photos/1600/1200"` and use `@$HOME/test.jpg` in the command |
| 9 | Cannot find the Upload option in Cloud Shell | Toolbar icons are hidden on a small screen | Zoom the browser out (Ctrl and minus), or skip upload and use the `curl -L -o` download from Step 10.1 |
| 10 | Settings were added but nothing changed | Settings were not applied | Click **Apply → Confirm** on the Environment variables page. The Apply button should turn grey |
| 11 | Value shows only dots (●●●) in the setting panel | Azure hides secret values | Normal. Click the eye icon to verify, or use **Show values** on the list |
| 12 | Compressed file is **larger** than the original (for example 31 KB to 40 KB) | The source image was already heavily compressed, so re-encoding adds size | Test with a larger, high-quality image (Step 10.4) |
| 13 | `404 File not found in source container` | The `name` in the compress call does not match the saved file, or the file was never saved | Call `save_image` first and use exactly the same `?name=` value |
| 14 | `400 Provide ?name=photo.jpg in the URL` | The `name` query parameter is missing | Add `?name=yourfile.jpg` to the URL |
| 15 | `400 Image body is empty` | The POST request had no file data | Use `--data-binary @$HOME/yourfile.jpg` in the curl command |
| 16 | Cloud Shell session reset and files or the project folder are gone | Cloud Shell sessions are ephemeral | The deployed functions are unaffected. Only re-create the project if you need to redeploy (Step 6 to Step 9) |
| 17 | First request is slow (10 to 20 seconds) | Cold start on the Consumption plan | Wait and retry. Later requests are faster |
| 18 | `AzureWebJobsSecretStorage` was changed by mistake | Confused with `AzureWebJobsStorage` | Restore its original value, or delete it so Azure uses its default. Our code does not need it |

---

## Summary

- Created a Storage Account with `source` and `destination` containers.
- Created a Function App (Node.js 24 LTS, Consumption) and configured its app settings.
- Built two serverless HTTP APIs with Azure Functions (Node.js, V4 model).
- `save_image` stores an uploaded image in `source` and `destination`.
- `compress_image` resizes and compresses the image from `source` and stores it in `destination`.
- Configuration is kept in app settings, so no secrets are written in code.
- Verified end to end with `curl` and the Storage containers.

**Production notes:** use a separate storage account for `AzureWebJobsStorage`, replace `anonymous` access with function keys or Microsoft Entra ID, and never publish connection strings or account keys.

`#Azure` `#AzureFunctions` `#Serverless` `#CloudComputing` `#NodeJS` `#BlobStorage` `#DevOps`
