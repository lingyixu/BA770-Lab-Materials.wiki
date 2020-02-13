## Create a regular Datalab instance
* Open Cloud Shell and enter: `datalab create <instance-name>`   
    * Database instance name rules: The name of the instance must start with a lowercase letter, followed by up to 63 lowercase letters, numbers, or hyphens, and cannot end with a hyphen.   
    * When prompted, choose the zone number for <7> us-central1-c.   
    * When prompted for a passphrase, press Enter for no passphrase, and then again to confirm.   
* When seeing the following output, the instance has been successfully created:   
  `The connection to datalab is now open and will remain until this command is killed.`   
  `Click on the *Web Preview* (square button at top-right), select *Change port > Port 8081*, and start using Datalab.`   
* Click the Web Preview icon, change port to 8081, and click "Change and Preview" to open Datalab homepage. Or simple click the link http://localhost:8081 in Shell output.   
* For reconnecting, open Cloud Shell and enter: `datalab connect <instance-name> --no-user-checking`   

## Create a GPU Datalab instance
* Open Cloud Shell and enter: `datalab beta create-gpu <instance-name>`   
  * Change instance configurations if necessary.   
* Reference: https://cloud.google.com/datalab/docs/reference/command-line/create