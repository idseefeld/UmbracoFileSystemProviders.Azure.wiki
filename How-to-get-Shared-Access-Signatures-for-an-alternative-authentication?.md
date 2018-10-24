Meanwhile the **M**icrosoft **A**zure **S**torage **E**xplorer is a powerfull tool to deal with your Azure Storages.
Read more details and download _MASE_ on: https://docs.microsoft.com/de-de/azure/vs-azure-tools-storage-manage-with-storage-explorer?tabs=windows
In this article I give you a short walkthrough the menus of _MASE_ for getting _SAS_ tokens.
There are two different kinds of _SAS_ tokens:

**1. Account SAS**

This is defined on account level. Even with full rights configured it has some limititaions compared to Shared Key authentication. 

**2. Service SAS**

This is defined directly on a certain servcie e.g. blob container. It may grant **r**ead, **w**rite, **d**elete and **l**ist permissions.
Service _SAS_ can reference an _Access Policy_ which is also can be defined for each blob container. This gives you a simple way to withdraw / invalidate such SASs without renewing the Shared Access Key.

## Let's start with account sas
![Account level context menu](https://github.com/idseefeld/wiki/blob/master/MASE/MASE-account-sas.png)
![Account SAS for read, write, delete, list on blob valid for 100 years](https://github.com/idseefeld/wiki/blob/master/MASE/MASE-account-sas-dialog-blob-110y.png)
![Account SAS create result dialog](https://github.com/idseefeld/wiki/blob/master/MASE/MASE-account-sas-create-result-dialog.png)
You can copy the _Connection String_ result directly into the parameter "connectionString" `of ~/config/FileSystemProviders.config` or appSetting "AzureBlobFileSystem.ConnectionString:media" of main `~/web.config`.
`SharedAccessSignature=sv=2018-03-28&ss=b&srt=sco&sp=rwdl&st=2018-10-24T17%3A43%3A43Z&se=2118-10-25T17%3A43%3A00Z&sig=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX;BlobEndpoint=https://idseefeld.blob.core.windows.net/;`