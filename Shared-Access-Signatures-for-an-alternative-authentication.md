# How to get Shared Access Signatures for an alternative authentication?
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
You cannot copy the _Connection String_ result directly into the parameter "connectionString" `of ~/config/FileSystemProviders.config` or appSetting "AzureBlobFileSystem.ConnectionString:media" of main `~/web.config`:

```xml
SharedAccessSignature=sv=2018-03-28&ss=b&srt=sco&sp=rwdl&st=2018-10-24T17%3A43%3A43Z&se=2118-10-25T17%3A43%3A00Z&sig=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX;BlobEndpoint=https://[accountName].blob.core.windows.net/;
```

Because single & characters are not valid in xml / web.config files. Replace each & with `&amp;`:

```xml
SharedAccessSignature=sv=2018-03-28&amp;ss=b&amp;srt=sco&amp;sp=rwdl&amp;st=2018-10-24T17%3A43%3A43Z&amp;se=2118-10-25T17%3A43%3A00Z&amp;sig=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX;BlobEndpoint=https://[accountName].blob.core.windows.net/;
```

## Service SAS
You can create similar _SAS_ tokens on each blob container. But more interesting is using an _Access Policy_ which you also create on blob containers. After you have created an _Access Policy_ you can create a _SAS_ token based on or referencing such policy. When you need to withdraw permissions later on you only have to delete or change the policy. See some screenshots:
![Blob Container context menu: Manage Access Policies ](https://github.com/idseefeld/wiki/blob/master/MASE/MASE-service-sas-access-polices-menu.png)
![Manage Access Policies dialog](https://github.com/idseefeld/wiki/blob/master/MASE/MASE-service-sas-access-policy-dialog.png)
![Choose one policy](https://github.com/idseefeld/wiki/blob/master/MASE/MASE-service-sas-get-dialog.png)
![get policy base SAS for blob container](https://github.com/idseefeld/wiki/blob/master/MASE/MASE-service-sas-get-dialog-2.png)
![Create SAS result dialog](https://github.com/idseefeld/wiki/blob/master/MASE/MASE-servcie-sas-create-result-dialog.png)

_MASE_ does not provide a _connection string_ for service SAS tokens. But you can create one using the _Query string_ copy option:
1. remove the leading ?
2. replace & by `&amp;`
3. prefix the result with: SharedAccessSignature=
4. suffix the result with: ;BlobEndpoint=https://[accountName].blob.core.windows.net/;

```xml
SharedAccessSignature=sv=2018-03-28&amp;si=private-1658A19C7A4-read&amp;sr=c&amp;sig=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX;BlobEndpoint=https://[accountName].blob.core.windows.net/;
```
**Important:** The UmbracoFileSystemProviders.Azure needs read, write, delete and list permissions!

For further details read https://docs.microsoft.com/en-us/rest/api/storageservices/delegating-access-with-a-shared-access-signature and sub sections.