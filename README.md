# Azure Static Website

An HTML/CSS site deployed with Azure Blob Storage static hosting. The repository contains the site source and Azure Portal screenshots showing the storage account, uploaded files and deployed page.

## Preview locally

Clone the repository and open [index.html](index.html) in your browser. Keep [style.css](style.css) in the same folder. A build step is unnecessary.

## Architecture

The browser requests the Azure Storage static website endpoint. Azure serves `index.html` and `style.css` from the `$web` container.

## Deploy to Azure

Prerequisites: an Azure subscription and a Storage account that supports static website hosting.

1. In the Azure Portal, open the storage account and enable **Static website**.
2. Set the index document to `index.html` and save.
3. Upload `index.html` and `style.css` to the `$web` container.
4. Open the primary static website endpoint and verify that the HTML and CSS load.

See [Microsoft's hosting guide](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website-how-to) for portal and CLI instructions.

## Deployment evidence

- [Storage account](Images/Storage%20Account.png)
- [Files in the web container](Images/Web%20Container.png)
- [Deployed page screenshot](Images/Static%20Website.png)

Yousuf Junaid configured the static host and documented the deployment.
