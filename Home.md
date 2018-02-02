# Creating a Google Cloud Platform project

  * Open an account with Google Cloud Platform. https://cloud.google.com/free/

  * Go to your dashboard and create a project. http://console.cloud.google.com

  * Go to the developer's console and enable the Speech & Cloud Storage APIs http://console.developers.google.com


  * Generate a "service account" credential for this project. Click on Credentials in developer's console.


  * Give this account "Editor" permissions on the project. Click on the account. On the next page, click Permissions.


  * Download the credential JSON file.


  * Put the file in a folder named `_SECRETS` outside the repo folder.
   If the repo is in "govmeeting", this folder is `govmeeting/../_SECRETS`.


  * Rename the file `TranscribeAudio.json`.

NOTE: The above are the steps, as I remember doing them. I am sure that some details could be added.
If there is something essential missing, please create an issue in the main project and give it the "Wiki" label.
*    https://github.com/govmeeting/govmeeting/issues

Github does not yet support Pull Requests on a Wiki repository.


## Testing

  * Set the startup project in Visual Studio to `Backend/ProcessingIncoming`. Press F5.


  * Copy (don't move) one of the sample MP4 files from testdata to Datafiles/INCOMING.

  The program will now recognize that a new file has appeared and start processing it.
  The MP4 file will be moved to "COMPLETED" when done. You will see the results in the
  sufolders of DATAFILES and Server/wwwroot/assets which were created.
