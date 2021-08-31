> **Note:** This method (Client Credential Login) is deprecated. For future development, it is recommended to use more secure authentication methods such as Microsoft Entra ID or certificate-based authentication.

Client Credential Login allows you to authenticate to SharePoint as an application using a client ID and client secret. To use this method, you must first register an application in SharePoint and grant it the necessary permissions.

1. Create an app and grant permissions to it in SharePoint. For more information, see [Granting access using SharePoint App-Only](https://learn.microsoft.com/en-us/sharepoint/dev/solution-guidance/security-apponly-azureacs).

2. Open a PowerShell 7 prompt.

3. Run the `Connect-KshSite` cmdlet.

```pwsh
Connect-KshSite -Url 'https://<tenantname>.sharepoint.com' -ClientId '<clientid>' -ClientSecret '<clientsecret>'
```
