### Grant the "Secret Manager Secret Accessor" Role:

The error message specifically mentions the missing `secretmanager.versions.access` permission. This permission is granted by the **Secret Manager Secret Accessor** role.

#### In the Google Cloud Console:

- Go to IAM & Admin > IAM.
- Find the service account or user you're using.
- Click the **Edit principal** (_pencil_) icon.
- Click **Add Another Role.**
- Search for and select the **Secret Manager Secret Accessor** role.
- Click Save.