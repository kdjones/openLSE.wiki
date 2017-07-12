### Keeping Any Legacy Files
If you want to keep any of the files you have used (i.e. configurations, network models, etc) from the openLSE directory, locate them and copy them to a safe location somewhere else on the file system.

### Deleting the Service
1. Launch the Windows Services Manager by hitting the Windows key and typing `services`.
2. Locate the service named `openLSE` and stop the service.
3. Run the Command Prompt as an Administrator.
4. From the command line type: `sc.exe delete openLSE`

### Removing the openLSE Directory and its Contents
1. Navigate to `C:\Program Files\Grid Protection Alliance` and delete the directory titled `openLSE`.