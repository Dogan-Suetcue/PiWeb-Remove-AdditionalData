## PowerShell Script for Deleting PiWeb Additional Data

### Description

The Remove-AdditionalData PowerShell function is designed to remove additional data from the PiWeb database based on specified parameters. This function allows users to filter data by entity type, file extension, and date range, and optionally generate a detailed report of the deletion process.
⚠ **Warning:** Before executing this script, ensure that you create a backup of your database to prevent unintended data loss.

### Usage

To use the Remove-AdditionalData script, follow these steps:

- **Download the Script**: Obtain the archive that contains the Remove-AdditionalData script from [here](https://github.com/Dogan-Suetcue/PiWeb-Remove-AdditionalData/releases/download/v1.1.0/RemoveAdditionalData.zip).
- **Open PowerShell**: Launch PowerShell on your computer.
- **Navigate to the archive location**: Use the Set-Location Cmdlet to change the directory to the location where the archive is saved. For example: `Set-Location C:\Path\To\Your\Location`
- **Expand the archive**: Use the Expand-Archive Cmdlet to expand the archive. For example: `Expand-Archive .\RemoveAdditionalData.zip`
- **Navigate to the script folder**: Use the Set-Location Cmdlet to change the directory to the location where the script is saved. For example: `Set-Location .\RemoveAdditionalData`
- **Unblock the Script**: If you downloaded the script from the internet, it might be blocked. Unblock the script using the following command: `Get-ChildItem -Include @('*.ps1', '*.psm1') -Recurse | Unblock-File`
- **Run the Script**: Execute the script with or without custom parameters. The script loads its default settings and overrides only those values explicitly provided on the command line. Before deleting any data, it displays all effective parameters and requires the user to type `yes` to confirm. Any other response cancels the operation.
  - **Use default parameters**:
    ```powershell
    .\Remove-AdditionalData.ps1
    ```
  - **Override selected parameters** (all omitted parameters retain their defaults):
    ```powershell
    .\Remove-AdditionalData.ps1 -BaseURL 'https://hostname:8080' -Entity @('measurement', 'value') -Exclude @('png', 'jpg') -RelativeDaysStart 60 -RelativeDaysEnd 30 -RelativeDaysStep 10 -LogFilePath 'C:\Logs\MyLog.txt' -DetailedReport 1
    ```
  - **Review and confirm**: Check the displayed parameter table carefully. Type `yes` to start the deletion, or enter anything else to cancel without deleting data.

#### Function Parameters

- **BaseURL**: The URL of the database to be queried. Default value is 'https://localhost:8080'.
- **Entity**: A list of entities to be queried. Possible values are: 'part', 'characteristic', 'measurement', 'value'. Default value is 'value'.
- **Exclude**: A list of file extensions to filter out from deletion. Default value is @().
- **RelativeDaysStart**: The start point of the period to check, in days from today. Default value is 365.
- **RelativeDaysEnd**: The end point of the period to check, in days from today. Default value is 14.
- **RelativeDaysStep**: The number of days to group together. Default value is 30.
- **DetailedReport**: If specified, a detailed report will be generated including part paths and file sizes. Default value is '0'.
- **LogFilePath**: The path to the log file where the results should be saved. Default value is '.\PiWebAdditionalDataDeletionLog.txt'.

### Process Flow

- The script begins by importing the required modules (Common.psm1, PiWebHelper.psm1, Helper.psm1).
- The Test-PSVersion function is called to ensure that the current PowerShell version meets the required minimum version (7.5.1). If the version is insufficient, the script exits.
- The script loads the default parameters and overrides any values explicitly supplied on the command line.
- The effective parameters are displayed for review.
- The user must type `yes` to confirm deletion. Any other input cancels the operation.
- After confirmation, the script iterates over the specified date range, deleting outdated additional data for the specified entities.
- All operations and results are logged in the specified log file, including any errors encountered during execution.

### Requirements

- PowerShell 7.5.1 or later
- Access to the PiWeb database
- If Basic Authentication is required, a username and password must be provided

### Additional Resources

For more details on working with the PiWeb Raw Data Service, visit the official GitHub page: [PiWeb RawData Service GitHub](https://zeiss-piweb.github.io/PiWeb-Api/rawdataservice)

### License

This script is provided under the MIT license.
