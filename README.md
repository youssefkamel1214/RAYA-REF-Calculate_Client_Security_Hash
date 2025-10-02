### Documentation is included in the Documentation folder ###


### REFrameWork Template ###
**Robotic Enterprise Framework**

* Built on top of *Transactional Business Process* template
* Uses *State Machine* layout for the phases of automation project
* Offers high level logging, exception handling and recovery
* Keeps external settings in *Config.xlsx* file and Orchestrator assets
* Pulls credentials from Orchestrator assets and *Windows Credential Manager*
* Gets transaction data from Orchestrator queue and updates back status
* Takes screenshots in case of system exceptions


### How It Works ###

1. **INITIALIZE PROCESS**
 + ./Framework/*InitiAllSettings* - Load configuration data from Config.xlsx file and from assets
 + ./Framework/*GetAppCredential* - Retrieve credentials from Orchestrator assets or local Windows Credential Manager
 + ./Framework/*InitiAllApplications* - Open and login to applications used throughout the process

2. **GET TRANSACTION DATA**
 + ./Framework/*GetTransactionData* - Fetches transactions from an Orchestrator queue defined by Config("OrchestratorQueueName") or any other configured data source

3. **PROCESS TRANSACTION**
 + *Process* - Process trasaction and invoke other workflows related to the process being automated 
 + ./Framework/*SetTransactionStatus* - Updates the status of the processed transaction (Orchestrator transactions by default): Success, Business Rule Exception or System Exception

4. **END PROCESS**
 + ./Framework/*CloseAllApplications* - Logs out and closes applications used throughout the process
# RAYA-REF-Calculate_Client_Security_Hash

## Overview
This project is an RPA (Robotic Process Automation) solution built with UiPath REFramework. It automates the process of extracting client data, generating a security hash, and updating work items in the Acme System.

## Main Process Flow
The automation follows these main steps:

1. **Initialization**
	- Reads configuration from `Data/Config.xlsx`.
	- Initializes all required applications and settings.
	- Cleans up any previous application instances.

2. **Populate Transaction Data**
	- Navigates to the Work Items page in Acme System.
	- Extracts all work items data.
	- Populates the Orchestrator queue with extracted items for processing.

3. **Process Workflow**
	- For each transaction item:
	  - Navigates to the specific Work Item page.
	  - Extracts client data (Name, ID, Country).
	  - Uses the SHA Generator system to generate a security hash.
	  - Updates the Work Item with the result (Completed/Rejected) and the hash or error message.

4. **End Process**
	- Closes all applications and performs cleanup.

## Key Components
- `Main.xaml`: Orchestrates the overall process using a state machine.
- `Framework/PopulateTransactionAndUploadData.xaml`: Handles extraction and queue population of work items.
- `Framework/ProcessWorkFlow.xaml`: Manages the processing of each work item, including SHA generation and updating.
- `AcmeSystem1/Dispachter/` and `AcmeSystem1/Performer/`: Contains workflows for navigation, extraction, and updating work items.
- `SHAGenrator/Performer/`: Workflows for interacting with the SHA Generator system.

## Configuration
- All settings and constants are managed in `Data/Config.xlsx`.
- Input, Output, and Temp folders are available for data management.

## Exception Handling
- Business and system exceptions are logged and handled according to REFramework best practices.
- Screenshots of exceptions are saved in `Exceptions_Screenshots/`.

## Test Cases
- Automated test cases are available in the `Tests/` folder for key workflows.

## Process Demonstration
Below is a demonstration GIF of the process:

![Process Video](Proccess%20Video.gif)

## Documentation
- For detailed REFramework documentation, see `Documentation/REFramework Documentation-EN.pdf`.

## License
See `LICENSE` for project licensing information.


### For New Project ###

1. Check the Config.xlsx file and add/customize any required fields and values
2. Implement InitiAllApplications.xaml and CloseAllApplicatoins.xaml workflows, linking them in the Config.xlsx fields
3. Implement GetTransactionData.xaml and SetTransactionStatus.xaml according to the transaction type being used (Orchestrator queues by default)
4. Implement Process.xaml workflow and invoke other workflows related to the process being automated
