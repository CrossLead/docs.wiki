Perform the following as a G Suite admin:

## 1. Create a service account at https://console.cloud.google.com/apis/credentials
- Click "Create Credentials" button, select "Service account key"
- Select "New Service Account" under the "Service account" dropdown
- Enter any name, such as "CrossLead Integration"
- Select "Project -> Owner" for the role
- Select JSON for the key type

## 2. Go to https://console.cloud.google.com/iam-admin/serviceaccounts
- Find the service account just created
- Click the three vertical dots
- Click "Edit"
- Click the checkbox for "Enable G Suite Domain-wide Delegation" then Save
- Click the three vertical dots
- Click "Create key"
- Choose JSON and save the file on your computer (You will send this file to your CrossLead Account Manager)
- Click "View Client ID" under the far right "Options" column
- Copy the "Client ID" value. It is typically a long number

## 3. Go to https://admin.google.com
- Click "Security"
- Click "Show More"
- Click "Advanced Settings"
- Click "Manage API client access"
- Enter the long "Client ID" number in the text box "Client Name"
- Enter the following in the text box "One or More API Scopes":
  - For Google Calendar: https://www.googleapis.com/auth/calendar.readonly
  - For Google Gmail: https://www.googleapis.com/auth/gmail.readonly
    - See https://developers.google.com/identity/protocols/googlescopes for more details on auth scopes
- Click "Authorize"

## 4. Enable each Google API
- For Google Calendar, go to https://console.developers.google.com/apis/api/calendar/overview
- For Google Gmail, go to https://console.developers.google.com/apis/api/gmail.googleapis.com/overview
- Click "Enable" near the center of the main page area (next to the title "Google Calendar API" or "Gmail API")