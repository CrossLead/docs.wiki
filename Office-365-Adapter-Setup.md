## Description
CrossLead offers adapters with various 3rd party vendors such as Microsoft Office 365. Please perform the following steps to configure your integration.

## Prerequisites
- Be a domain administrator / Office 365 admin for an Office 365 business account with Azure AD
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
    - `-keyout key.pem`: The command will output a private key file to this path. Note the path for use in later steps.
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
- Select your directory
  - Click "All services" in the left nav
  - Click "Azure Active Active Directory" in the flyout menu
  - Click "Switch directory" if your desired directory is not the default
- Click "App Registrations" under the "Manage" section
- Click "+ New application registration"
- Enter the following information, then click "Create":
  - Name: `CrossLead Office 365 integration` (or something similar of your choice)
  - Application type: `Web app / API` (should be selected by default)
  - Sign-on URL: `https://127.0.0.1:8889/`
    - For every CrossLead app you add to your Office 365 setup, you may need to decrement the port number. If you have one configuration with 8889, you may need to make the next app configuration use 8888.  This port number would be substituted for every 8889 in the instructions below if necessary.
- Record the "Application ID" value. We will refer to this value as `APP_ID` in a future step.
- Record the "Object ID" value. We will refer to this value as `OBJECT_ID` in a future step.
- Click "Settings", "Required Permissions", "+ Add", "Select an API"
- Select "Office 365 Exchange Online (Microsoft.Exchange)"
- Under "Application Permissions", check the following:
  - Read calendars in all mailboxes
- Under "Delegated Permissions", check the following:
  - Read user calendars
- Confirm by clicking "Select" and then "Done"
- Click "Manifest"
- Change the `keyCredentials` line to the following using some values you noted earlier:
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
