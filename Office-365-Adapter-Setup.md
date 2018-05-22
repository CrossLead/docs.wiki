## Description
CrossLead offers integrations with various 3rd party vendors such as Microsoft Office 365. Please perform the following steps to configure your integration.

## Prerequisites
- Domain administrator / admin rights for an Office 365 business account with Azure AD
- An application for generating an SSL certificate, such as [OpenSSL](https://www.openssl.org/)

## 1. Generate a self-signed certificate
- Generate the certificate using your chosen toolkit
  - Example using [OpenSSL](https://www.openssl.org/):
```bash
openssl req -x509 -newkey rsa:2048 -keyout key.pem -nodes -out cert.pem -days 3650
```
  - Notes on arguments:
    - `-newkey rsa:2048`: Office 365 requires RSA256 encryption and a 2048 bit certificate
    - `-days 3650`: Number of days the certificate should be valid. When the certificate expires, you must generate a new certificate as well as update your integration's application manifest (see the [Create an Office 365 application](#2-create-an-office-365-application) section below)
    - `-keyout key.pem`: The command will output a private key file to this path. Note the path for use in later steps. The contents of this file should look similar to the following:
```
-----BEGIN RSA PRIVATE KEY-----
MIICXAIBAAKBgQCD3ySCI5J53hJy9ZRH8Yy5XYLBjqUeL1n3dy9JsCStKmGH5POK
2A2DyFvGR80+WBjcwy7R6wHNslUVorE7TMGHQJMLJLETEqaCQKym7qsnVYGGQ1KM
...
-----END RSA PRIVATE KEY-----
```
    - `-out cert.pem`: The command will output a public certificate to this path. Note the path for use in later steps.
  - `openssl` will prompt your with a series of questions about the certificate. You may fill in these details as you wish, but here are some sample values you can also use:
```bash
Country Name (2 letter code) [AU]:US
State or Province Name (full name) [Some-State]:DC
Locality Name (eg, city) []:Washington
Organization Name (eg, company) [Internet Widgits Pty Ltd]:CrossLead
Organizational Unit Name (eg, section) []:CrossLead
Common Name (eg, YOUR name) []:CrossLead
Email Address []:support@crosslead.com
```
- Extra data from the certificate
  - You will need to extract the base64 encoded value of the certificate and its hash, as well as generate a certificate ID.
  - Example using [Windows PowerShell](https://docs.microsoft.com/en-us/powershell/):
```powershell
PS C:\tmp> $cer = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2
PS C:\tmp> $cer.Import("c:\absolute\path\to\cert.pem")
PS C:\tmp> $bin = $cer.GetRawCertData()
PS C:\tmp> $base64Value = [System.Convert]::ToBase64String($bin)
PS C:\tmp> $bin = $cer.GetCertHash()
PS C:\tmp> $base64Thumbprint = [System.Convert]::ToBase64String($bin)
PS C:\tmp> $keyid = [System.Guid]::NewGuid().ToString()
```
  - After you execute the above, note the following values stored in the variables:
```powershell
PS C:\tmp> echo $base64value
```
  - We will reference the above value as `CERT_VALUE` in a future step
```powershell
PS C:\tmp> echo $base64Thumbprint
```
  - We will reference the above as `CERT_THUMBPRINT` in a future step
```powershell
PS C:\tmp> echo $keyid
```
  - We will reference the above as `CERT_KEYID` in a future step

## 2. Create an Office 365 application
- Login to the Azure Active Directory admin center at https://aad.portal.azure.com
- Click "All services" in the left nav
- Click "Azure Active Directory" in the flyout menu
- Click "Properties" under the "Manage" section
- Record the long identifier listed under "Directory ID". We will refer to this value as `TENANT_ID` in a step below
  - Example reference value: `1df75e2f-cc92-4387-b13e-3b768e05501a`
- Click "App Registrations" under the "Manage" section
- Click "+ New application registration"
- Enter the following information, then click "Create":
  - Name: `CrossLead Office 365 integration` (or something similar of your choice)
  - Application type: `Web app / API` (should be selected by default)
  - Sign-on URL: `https://127.0.0.1:8889/`
    - For every CrossLead app you add to your Office 365 setup, you will need to enter a different port number. If you have one configuration with 8889, you may need to make the next app configuration use 8888.  This port number would be substituted for every 8889 in the instructions below if necessary and will be referenced as `PORT`.
- Record the "Application ID" value. We will refer to this value as `APP_ID` in a future step.
- Click "Settings", "Required Permissions", "+ Add", "Select an API"
- Select "Office 365 Exchange Online (Microsoft.Exchange)"
- Under "Application Permissions", check the following:
  - Read calendars in all mailboxes
- Under "Delegated Permissions", check the following:
  - Read user calendars
- Confirm by clicking "Select" and then "Done"
- Click "Manifest"
- Change the `keyCredentials` line to the following using some values you noted earlier (e.g. substitute the value of `CERT_THUMBPRINT`, `CERT_KEYID`, and `CERT_VALUE` with the longer values from before):
```json
"keyCredentials": [{
  "customKeyIdentifier": "CERT_THUMBPRINT",
  "keyId": "CERT_KEYID",
  "type": "AsymmetricX509Cert",
  "usage": "Verify",
  "value": "CERT_VALUE"
}],
```
- Click "Save"

## 3. Grant consent to the Office 365 application
- Modify the following URL with the values of `APP_ID` and `PORT` that you recorded earlier:
  - https://<span></span>login.microsoftonline.com/common/oauth2/authorize?client_id= `{APP_ID}` &response_type=code&redirect_uri=https%3A%2F%2F127.0.0.1: `{PORT}` %2F&response_mode=query&resource=https%3A%2F%2Foutlook.office365.com%2F&state=12345
  - An example filled in URL: https://login.microsoftonline.com/common/oauth2/authorize?client_id=83e150f4-a394-49fe-9804-819b55c0f1b7&response_type=code&redirect_uri=https%3A%2F%2F127.0.0.1:8888%2F&response_mode=query&resource=https%3A%2F%2Foutlook.office365.com%2F&state=12345
- Navigate to the URL in your browser
  - If you are prompted to give permissions, do so
- You should be redirected to a blank or error page with the same URL you entered for "Sign-on URL" above
  - This is because our integration does not have a User Interface as it only consists of server-to-server communication
  - Arriving at this page confirms that you have properly granted consent to the Office 365 integration

## 4. Setup integration in CrossLead
- Login to CrossLead
- In the main top nav, expand "More", expand "Admin", and select "Admin Adapters"
  - If you do not see any of these entries, contact support@crosslead.com to grant your account administrative permissions
- Click "+ Add Adapter"
- Select "Office 365 Calendar"
- Fill in the fields as follows:
  - Email: The email address of your Office 365 admin account
  - Client ID: The value of `APP_ID` you recorded earlier
  - Tenant ID: The value of `TENANT_ID` you recorded earlier
  - Certificate Thumbprint: The value of `CERT_THUMBPRINT` you recorded earlier
  - Certificate: The full contents of the `key.pem` file you generated earlier (open the file in a text editor and copy-paste the contents into this field)
- Click "Test Connection"
  - If a message other than "Successfully Connected" appears, please contact support@crosslead.com
- Click "Save"
- Select optional data fields to retrieve from Office 365 during calendar synchronization 
  - Check the box next to each additional field and click save to include that field.  Doing so will result in the downloading of that data field.
  - Uncheck the box next to each field to prevent that part of the email message data from being downloaded.
