# Documents and Paperless

Each contract has a **Documents** card for the policy, invoices, letters and emails.

## Uploads

PDF, JPG, PNG, WebP, DOCX, XLSX, ODT, ODS, TXT and EML up to 20 MB. Files are stored under `media/documents/<year>/<reference>/` and only delivered to users who may read the contract. Editors add, rename and delete documents. [Details](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#documents)

## Paperless-ngx

If you keep your paperwork in [Paperless-ngx](https://docs.paperless-ngx.com/), choose a mode under **Administration › Paperless**:

| Mode | Good for |
|---|---|
| **Off** | no Paperless |
| **Links only** | Paperless documents open in Paperless; everyone needs a Paperless account |
| **API** | Paperless documents open **inside Contracts Manager** for everyone who may read the contract, and uploads can be transferred to Paperless |

### Setting up the API

1. Create a Paperless user for Contracts Manager with permission to view and add documents and tags, to view correspondents and – recommended – to view tasks. It must be able to see the documents you link.
2. Create an API token for that user.
3. Enter address and token in **Administration › Paperless**, choose **API** and click **Test**.

[Full guide](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#setting-up-the-api)

### Linking a Paperless document

Add a document with the source **Paperless** and enter the document ID – it appears in the Paperless address bar, e.g. `…/documents/123/details`. For the contract partner you can enter the **correspondent ID**; uploads transferred to Paperless then get that correspondent.

### Transferring uploads

With the API, uploads get a button **Transfer to Paperless**. The worker uploads the file with title, tags, an optional user tag (e.g. `CM-anna`) and the correspondent, then stores the new Paperless ID. If the file is already in Paperless, that document is linked instead. Errors appear below the document with **Try again**; problems are covered in [Troubleshooting](Troubleshooting#paperless).
