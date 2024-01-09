The written out tests scenarios are designed to be extensive and therefore might seem overwhelming - just be aware that it is likely that you are able to do multiple at the same time! The scenarios are created & categorized according to their application pages. 

The simplest way to test, is just to first look through the list to get a feel how it is build up and organised!




# LANGUAGE SELECTION

![image](https://github.com/stereum-dev/ethereum-node/assets/82385103/ea285cc1-ca25-489e-83f1-be80d9d419d6)

## OPERATING SYSTEM SUPPORT

| ID     | Category                                | Description                                                                          |
|--------|-----------------------------------------|--------------------------------------------------------------------------------------|
| OS-01 | OS - Windows   | Check response when installing Stereum on Windows |
| OS-02 | OS - MacOS     | Check response when installing Stereum on MacOS   |
| OS-03 | OS - Linux     | Check response when installing Stereum on Linux   |

## LANGUAGE SELECTION

| ID     | Category                                | Description                                                                          |
|--------|-----------------------------------------|--------------------------------------------------------------------------------------|
| LS-01  | Language Selection                 | Check response on selecting a language               |
| LS-02  | Language Selection (Non Integrated) | Check language selection with non-existent language |
| LS-03  | Language Selection Persistence     | Check language selection persistence when opening/closing Stereum |
| LS-04  | Change Language Selection          | Check response when changing language in Stereum     |


<br>
<br>

## LOGIN PAGE

![login oage](https://github.com/stereum-dev/ethereum-node/assets/82385103/928ec330-2738-4d8d-8f85-6188b753f563)


### General

| ID     | Category                                | Description                                                                          |
|--------|-----------------------------------------|--------------------------------------------------------------------------------------|
| L-01  | Save (Valid) Server Connection Info | Check response when saving valid server connection info |
| L-02  | Save (Empty) Server Connection Info | Check response when saving empty server connection info |
| L-03  | Delete Server Connection Info      | Check response when deleting saved server connection info |


### Login with Password

| ID     | Category                                | Description                                                                          |
|--------|-----------------------------------------|--------------------------------------------------------------------------------------|
| L-PW-01  | Login (Valid)      | Check response on entering valid IP, Username & Password |
| L-PW-02  | Login (Valid) into Existing Node | Check response on entering valid IP, Username & Password with a prior node installed |
| L-PW-03  | Login (Invalid)    | Check response on entering invalid IP, Username or Password |
| L-PW-04  | Login (Empty)      | Check response on login with empty login details |

### Ports

| ID     | Category                                | Description                                                                          |
|--------|-----------------------------------------|--------------------------------------------------------------------------------------|
| L-PORT-01  | Using Default Port      | Check response on login into a Stereum Node using the default port (22) |
| L-PORT-02  | Using Non Default Port  | Check response on login into a Stereum Node using a non-default port |


### Login with SSH Key

| ID     | Category                                | Description                                                                          |
|--------|-----------------------------------------|--------------------------------------------------------------------------------------|
| L-SSH-01   | SSH Key Login (valid) | Check response on logging in using a valid SSH Key |
| L-SSH-02   | SSH Key Login (valid) into Existing Node | Check response on logging into an existing Node using a valid SSH Key |
| L-SSH-03   | SSH Key Login (Invalid) | Check response on logging in using an invalid SSH Key |
| L-SSH-04   | SSH Key Login (Empty) | Check response on logging in with no SSH Key selected |


### Login with SSH Key with Passphrase

| ID     | Category                                | Description                                                                          |
|--------|-----------------------------------------|--------------------------------------------------------------------------------------|
| L-SSH+PW-01  | SSH Key Login with Passphrase (valid) | Check response on logging in using a valid SSH Key with a password |
| L-SSH+PW-02  | SSH Key Login with Passphrase (valid) into Existing Node | Check response on logging into an existing Node using a valid SSH Key with a password |
| L-SSH+PW-03  | SSH Key Login with Passphrase (invalid) | Check response on logging in using an invalid SSH Key with a password |
| L-SSH+PW-04  | SSH Key Login with Passphrase (empty) | Check response on logging in with no SSH Key selected with a password |



<br>
<br>

## WELCOME PAGE

![welcomeee](https://github.com/stereum-dev/ethereum-node/assets/82385103/8e67a75e-95ea-4d68-8a81-4f51c2ef03dd)

### OS Check

| ID     | Category                                | Description                                                                          |
|--------|-----------------------------------------|--------------------------------------------------------------------------------------|
| WP-01  | OS Support Check with Supported OS      | Check response of the "Operating System" UI element on login with a supported OS      |
| WP-02  | OS Support Check with Non-Supported OS  | Check response of the "Operating System" UI element on login with a non-supported OS  |

### SERVER ACCESS MANAGEMENT

| ID     | Category                                | Description                                                                          |
|--------|-----------------------------------------|--------------------------------------------------------------------------------------|
| SAM-01 | Server Name Display   | Check response of the Server Name display     |
| SAM-02 | IP-Host Name Display  | Check response of the IP or Host Name display |
| SAM-03 | Machine Name Display  | Check response of the Machine Name display     |
| SAM-04 | Port Display          | Check response of the Port display             |
| SAM-05 | Change Password       | Check response when changing the server password |
| SAM-06 | SSH Key - Create New Key | Check response when creating a new SSH Key    |
| SAM-07 | SSH Key - Add an existing Key | Check response when adding an existing SSH Key |
| SAM-08 | SSH Key - Remove a SSH Key    | Check response when deleting an existing SSH Key |
You can copy and paste these tables into your Markdown document.

<br>
<br>

## One Click Installation

![image42424](https://github.com/stereum-dev/ethereum-node/assets/82385103/1cc9b4f0-6d4c-4102-9814-af35c92f9457)

### General

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| OCI-01 | Change Execution Client               | Check response on changing the Execution Client in the One Click Installation U.I.                 |
| OCI-02 | Change Consensus Client               | Check response on changing the Consensus Client in the One Click Installation U.I.                |
| OCI-03 | Change Validator Client               | Check response on changing the Validator Client in the One Click Installation U.I.                |
| OCI-04 | Change Data Path (Valid)              | Check response on changing defined datapath to an alternative datapath that is known to be valid  |
| OCI-05 | Change Datapath (Invalid)             | Check response on changing defined datapath to an alternative datapath that is known to be invalid|
| OCI-06 | Change Datapath (Empty)               | Check response on changing the defined datapath to an empty datapath                              |
| OCI-07 | Remove Monitoring Option (Stereum On ARM) | Check response on removing the Monitoring Option in the Stereum on ARM preset                  |

### Ethereum Mainnet

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| OCI-ETH-01 | Ethereum Mainnet - Staking Preset | Check response of choosing the "Staking" pre-set for Ethereum Mainnet |
| OCI-ETH-02 | Ethereum Mainnet - MEV boosted Staking Preset | Check response of choosing the "MEV Boosted Staking" pre-set for Ethereum Mainnet |
| OCI-ETH-03 | Ethereum Mainnet - SSV Network Preset | Check response of choosing the "SSV Network" pre-set for Ethereum Mainnet |
| OCI-ETH-04 | Ethereum Mainnet - OBOL Preset | Check response of choosing the "OBOL" pre-set for Ethereum Mainnet |
| OCI-ETH-05 | Ethereum Mainnet - Stereum On ARM Preset | Check response of choosing the "Stereum on ARM" pre-set for Ethereum Mainnet |
| OCI-ETH-06 | Ethereum Mainnet - Archive Preset | Check response of choosing the "Archive" pre-set for Ethereum Mainnet |

### Goerli Testnet

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| OCI-GOETH-01 | Ethereum Goerli Testnet - Staking Preset | Check response of choosing the "Staking" pre-set for Ethereum Goerli Testnet |
| OCI-GOETH-02 | Ethereum Goerli Testnet - MEV boosted Staking Preset | Check response of choosing the "MEV Boosted Staking" pre-set for Ethereum Goerli Testnet |
| OCI-GOETH-03 | Ethereum Goerli Testnet - SSV Network Preset | Check response of choosing the "SSV Network" pre-set for Ethereum Goerli Testnet |
| OCI-GOETH-04 | Ethereum Goerli Testnet - OBOL Preset | Check response of choosing the "OBOL" pre-set for Ethereum Goerli Testnet |
| OCI-GOETH-05 | Ethereum Goerli Testnet - Stereum On ARM Preset | Check response of choosing the "Stereum on ARM" pre-set for Ethereum Goerli Testnet |
| OCI-GOETH-06 | Ethereum Goerli Testnet - Archive Preset | Check response of choosing the "Archive" pre-set for Ethereum Goerli Testnet |



### Holesky Testnet

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| OCI-HOETH-01 | Ethereum Holesky Testnet - Staking Preset | Check response of choosing the "Staking" pre-set for Ethereum Holesky Testnet |
| OCI-HOETH-02 | Ethereum Holesky Testnet - MEV boosted Staking Preset | Check response of choosing the "MEV Boosted Staking" pre-set for Ethereum Holesky Testnet |
| OCI-HOETH-03 | Ethereum Holesky Testnet - Stereum On ARM Preset | Check response of choosing the "Stereum on ARM" pre-set for Ethereum Holesky Testnet |
| OCI-HOETH-04 | Ethereum Holesky Testnet -  Archive Preset | Check response of choosing the "Archive" pre-set for Ethereum Holesky Testnet |



### Sepolia Testnet

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| OCI-SEP-01 | Ethereum Sepolia Testnet - Staking Preset | Check response of choosing the "Staking" pre-set for Ethereum Sepolia Testnet |
| OCI-SEP-02 | Ethereum Sepolia Testnet - MEV boosted Staking Preset | Check response of choosing the "MEV Boosted Staking" pre-set for Ethereum Sepolia Testnet |
| OCI-SEP-03 | Ethereum Sepolia Testnet - Stereum On ARM Preset | Check response of choosing the "Stereum on ARM" pre-set for Ethereum Sepolia Testnet |
| OCI-SEP-04 | Ethereum Sepolia Testnet -  Archive Preset | Check response of choosing the "Archive" pre-set for Ethereum Sepolia Testnet |



### Gnosis Mainnet

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| OCI-GNO-01 | Gnosis Mainnet - Staking Preset | Check response of choosing the "Staking" pre-set for Gnosis Mainnet |
| OCI-GNO-02 | Gnosis Mainnet - Stereum on ARM | Check response of choosing the "Stereum on ARM" pre-set for Gnosis Mainnet |
| OCI-GNO-03 | Gnosis Mainnet - Archive Preset | Check response of choosing the "Archive" pre-set for Gnosis Mainnet |


### Checkpoint Sync

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| OCI-CS-01 | Checkpoint Sync (Valid) - Ethereum Mainnet | Check response on using Checkpoint Sync to sync a newly installed Node with a valid checkpoint on the Ethereum Mainnet |
| OCI-CS-02 | Checkpoint Sync (Valid) - Goerli Testnet | Check response on using Checkpoint Sync to sync a newly installed Node with a valid checkpoint on the Goerli Testnet |
| OCI-CS-03 | Checkpoint Sync (Valid) - Sepolia Testnet | Check response on using Checkpoint Sync to sync a newly installed Node with a valid checkpoint on the Sepolia Testnet |
| OCI-CS-04 | Checkpoint Sync (Valid) - Holesky Testnet | Check response on using Checkpoint Sync to sync a newly installed Node with a valid checkpoint on the Holesky Testnet |
| OCI-CS-05 | Checkpoint Sync (Valid) - Gnosis Mainnet | Check response on using Checkpoint Sync to sync a newly installed Node with a valid checkpoint on the Gnosis Mainnet |
| OCI-CS-06 | Checkpoint Sync with Invalid Checkpoint | Check response on using Checkpoint Sync to sync a newly installed Node with an invalid checkpoint |
| OCI-CS-07 | Checkpoint Sync with Empty Checkpoint | Check response on using Checkpoint Sync to sync a newly installed Node without defining a checkpoint |



### MEV Relays

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| OCI-MEV-01 | Add a MEV Boost Relay   | Check response on adding a new MEV Boost Relay in the MEV Boost Modal in One Click Installation |
| OCI-MEV-02 | Remove a MEV Boost Relay | Check response on removing an added MEV Boost Relay in the MEV Boost Modal in One Click Installation |
| OCI-MEV-03 | MEV Boost Relay List - Ethereum Mainnet | Check response of the displayed Relays when accessing the MEV Modal in One Click Installation for the Ethereum Mainnet |
| OCI-MEV-04 | MEV Boost Relay List - Goerli Testnet | Check response of the displayed Relays when accessing the MEV Modal in One Click Installation for the Goerli Testnet |
| OCI-MEV-05 | MEV Boost Relay List - Sepolia Testnet | Check response of the displayed Relays when accessing the MEV Modal in One Click Installation for the Sepolia Testnet |
| OCI-MEV-06 | MEV Boost Relay List - Holesky Testnet | Check response of the displayed Relays when accessing the MEV Modal in One Click Installation for the Holesky Testnet |
| OCI-MEV-07 | MEV Boost Relay List - Gnosis Mainnet | Check response of the displayed Relays when accessing the MEV Modal in One Click Installation for the Gnosis Mainnet |


<br>
<br>

## Custom Installation

![33232](https://github.com/stereum-dev/ethereum-node/assets/82385103/2753f8e9-a29f-416b-b1fa-559c15c9ede7)

### General

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
|  CI-01 | Change Datapath (Valid)  | Check response on changing defined datapath to an alternative datapath that is known to be valid |
|  CI-02 | Change Datapath (Invalid)| Check response on changing defined datapath to an alternative datapath that is known to be invalid |
|  CI-03 | Change Datapath (Empty)  | Check response on changing the defined datapath to an empty datapath |



### Remove Service

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| CI-RC-01 | Remove any service | Check response when removing a service from Stereum via the Custom Installation |



### Execution Client - Add Client

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| CI-EXC-01 | Check response on adding Geth to Stereum via Custom Installation |
| CI-EXC-02 | Check response on adding Hyperledger Besu to Stereum via Custom Installation |
| CI-EXC-03 | Check response on adding Nethermind to Stereum via Custom Installation |
| CI-EXC-04 | Check response on adding Erigon to Stereum via Custom Installation |
| CI-EXC-05 | Check response on adding Reth to Stereum via Custom Installation |


### Consensus Client - Add Client

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| CI-EXC-01 | Add Geth | Check response on adding Geth to Stereum via Custom Installation |
| CI-EXC-02 | Add Hyperledger Besu | Check response on adding Hyperledger Besu to Stereum via Custom Installation |
| CI-EXC-03 | Add Nethermind | Check response on adding Nethermind to Stereum via Custom Installation |
| CI-EXC-04 | Add Erigon | Check response on adding Erigon to Stereum via Custom Installation |
| CI-EXC-05 | Add Reth | Check response on adding Reth to Stereum via Custom Installation |


### Validator Client - Add Client

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| CI-VC-01 | Add Prysm Validator Client | Check response on adding Prysm validator client to Stereum |
| CI-VC-02 | Add Lighthouse Validator Client | Check response on adding Lighthouse validator client to Stereum |
| CI-VC-03 | Add Teku Validator Client | Check response on adding Teku Validator Client from Stereum |
| CI-VC-04 | Add Nimbus Validator Client | Check response on adding Nimbus Validator Client from Stereum |
| CI-VC-05 | Add Lodestar Validator Client | Check response on adding Lodestar Validator Client from Stereum |
| CI-VC-06 | Add Web3Signer Service | Check response on adding Web3Signer to Stereum |
| CI-VC-07 | Add SSV Network Service | Check response on adding SSV Network Service from Stereum |
| CI-VC-08 | Add Obol Service | Check response on adding Obol to Stereum |



### Services - Add Client

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| CI-MISC-01 | Add MEV Boost Service | Check response on adding MEV Boost to Stereum |
| CI-MISC-02 | Modify MEV Boost Relays when Adding | Check response on selecting MEV Boost relays when adding the service to Stereum |
| CI-MISC-03 | MEV Boost Relay List - Ethereum Mainnet | Check response of the displayed Relays when accessing the MEV Modal for the Ethereum Mainnet when adding MEV Boost |
| CI-MISC-04 | MEV Boost Relay List - Goerli Testnet | Check response of the displayed Relays when accessing the MEV Modal for the Goerli Testnet when adding MEV Boost |
| CI-MISC-05 | MEV Boost Relay List - Sepolia Testnet | Check response of the displayed Relays when accessing the MEV Modal for the Sepolia Testnet when adding MEV Boost |
| CI-MISC-06 | MEV Boost Relay List - Holesky Testnet | Check response of the displayed Relays when accessing the MEV Modal for the Holesky Testnet when adding MEV Boost |
| CI-MISC-07 | MEV Boost Relay List - Gnosis Mainnet | Check response of the displayed Relays when accessing the MEV Modal for the Gnosis Mainnet when adding MEV Boost |
| CI-MISC-08 | Add Grafana Service | Check response on adding Grafana to Stereum |
| CI-MISC-09 | Add Prometheus Service | Check response on adding Prometheus to Stereum |
| CI-MISC-10 | Add Prometheus Node Exporter Service | Check response on adding Prometheus Node Exporter to Stereum |
| CI-MISC-11 | Add Stereum Node Monitor Service | Check response on adding Stereum Node Monitor to Stereum |
| CI-MISC-12 | Add LIDO Validator Ejector | Check response on adding LIDO Validator Ejector to Stereum |
| CI-MISC-13 | Add LIDO Key API Service | Check response on adding LIDO Key API Service to Stereum |
| CI-MISC-14 | Add Beaconcha.in Metrics Exporter | Check response on adding Beaconcha.in Metrics Exporter |



## Server Reboot (when installing)

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| SER-REB-01 | touch /var/run/reboot-required on server and install Stereum Node | Check if reboot runs through |



## Config Import

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| CON-I-01 | Import a valid Node Config | Check response on importing a valid Node Config |
| CON-I-02 | Import an invalid Node Config | Check response on importing an invalid Node Config |


<br>
<br>

## Node Page

![image12](https://github.com/stereum-dev/ethereum-node/assets/82385103/ce32fbff-87de-43dc-a49a-7c93c6d1dd33)


### Client / Service Commands

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| NP-01 | Client / Service - Restart | Check response of restarting the Client / Service via the Client/Service associated button |
| NP-02 | Client / Service - Start / Stop | Check response of starting/stopping a Client / Services via the associated button. |
| NP-03 | Client / Service - Settings | Check response of making & confirming a change in the client's settings via the Client/Service associated button |
| NP-04 | Client / Service - Documentation | Check response of accessing a Client / Service's documentation via the associated Client's / Service's button. |
| NP-05 | Client / Service - Open Logs | Check response of accessing the Logs via the Client/Service associated button |
| NP-06 | Switch between Logs of Clients | Check response of switching the Client/Service Logs via Button |
| NP-07 | Execution Client - Resync - Genesis | Check response of resyncing an Execution Client via the Client's associated button using "Genesis" as sync source |
| NP-08 | Consensus Client - Resync - Genesis | Check response of resyncing a Consensus Client via the Client's associated button using "Genesis" as sync source |
| NP-09 | Consensus Client - Resync - Checkpoint Sync | Check response of resyncing a Consensus Client via the Client's associated button using "Checkpoint Sync" as sync source |
| NP-10 | Pruning (Geth) | Check response of initiating pruning on Geth via the associated button |
| NP-11 | Delete Lock Files (Teku) | Check response of Teku validator client when deleting the Lock Files via the associated button |
| NP-12 | Delete Lock File (Lodestar) | Check response of Lodestar validator client when deleting the Lock Files via the associated button |



### Server Info

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| NP-I-01 | Server IP displayed | Check if the IP displayed on the Node page is the correct IP |
| NP-I-02 | Server Name displayed | Check if the Server Name displayed on the Node page is the correct Server name |
| NP-I-03 | Network Config displayed | Check if the Network displayed on the Node page is the Network Config Installed |


### Whole Node Commands

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| NP-NC-01 | Turn Node On / Off - Simple | Check response of "Turn Node On/Off" Button on the Node Page |
| NP-NC-02 | Turn Node On / Off - Extended | Check response of "Turn Node On/Off" Button on the Node Page with one client having a different ON/OFF state than the others |
| NP-NC-03 | Export Node Config | Check response of "Export Node Config" Button on the Node Page |


### Node Page Alerts

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| NP-AN-01 | Block Fee Recipient - Alert | Check response of the Block Fee Recipient Alert on the Node Page when Alert Conditions are met |
| NP-AN-01a | Block Fee Recipient - Alert - Navigation | Check response of the Block Fee Recipient Alert on the Node Page when Alert Conditions are met & clicked |
| NP-AN-02 | Available Disk Space - Alert | Check response of the Storage Size Alert on the Node Page when Alert Conditions are met |
| NP-AN-02a | Available Disk Space - Alert - Navigation | Check response of the Storage Size Alert on the Node Page when Alert Conditions are met & clicked |
| NP-AN-03 | CPU Usage - Alert | Check response of the CPU Usage Alert on the Node Page when Alert Conditions are met |
| NP-AN-03a | CPU Usage - Alert - Navigation | Check response of the CPU Usage Alert on the Node Page when Alert Conditions are met & clicked |
| NP-AN-04 | RAM Usage - Alert | Check response of the RAM Usage Alert on the Node Page when Alert Conditions are met |
| NP-AN-04a | RAM Usage - Alert - Navigation | Check response of the RAM Usage Alert on the Node Page when Alert Conditions are met & clicked |
| NP-AN-05 | Sync Error - Alert | Check response of the Sync Error Alert on the Node Page when Alert Conditions are met |
| NP-AN-05a | Sync Error - Alert - Navigation | Check response of the Sync Error Alert on the Node Page when Alert Conditions are met & clicked |
| NP-AN-06 | Task Manager Error - Alert | Check response of the Task Manager Error Alert on the Node Page when a task fails |
| NP-AN-06a | Task Manager Error - Alert - Navigation | Check response of the Task Manager Error Alert on the Node Page when a task fails & clicked |


### Tutorials

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| NP-TUT-01 | Tutorial - Written Guides | Check response when accessing the Written Guides in the Tutorial Section |
| NP-TUT-02 | Tutorial - Video Guides | Check response when accessing the Video Guides in the Tutorial Section |
| NP-TUT-03 | Guided Tutorial - Stake with 32 ETH | Check response when accessing the integrated "Stake with 32 ETH" tutorial in the Tutorial Section |
| NP-TUT-04 | Guided Tutorial - RPC Connection | Check response when accessing the integrated "RPC Connection" tutorial in the Tutorial Section |

<br>
<br>

## Edit Node Page

![image123](https://github.com/stereum-dev/ethereum-node/assets/82385103/fd71203d-37d8-4620-b80c-a2021ec47fad)


### Modify Client Connections

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| ENP-MCC-01 | Modify Consensus Client Connection | Check response when modifying the Consensus Client Connections |
| ENP-MCC-02 | Modify Validator Client Connection | Check response when modifying the Validator Client Connections |

### Network Switch

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| ENP-NS-01 | Change Ethereum Mainnet to Holesky Testnet | Check response when changing the network of the node from Ethereum Mainnet to Holesky Testnet |
| ENP-NS-02 | Change Ethereum Mainnet to Goerli Testnet | Check response when changing the network of the node from Ethereum Mainnet to Goerli Testnet |
| ENP-NS-03 | Change Ethereum Mainnet to Sepolia Testnet | Check response when changing the network of the node from Ethereum Mainnet to Sepolia Testnet |
| ENP-NS-04 | Change Ethereum Mainnet to Gnosis Mainnet | Check response when changing the network of the node from Ethereum Mainnet to Gnosis Mainnet |
| ENP-NS-05 | Change Sepolia Testnet to Ethereum Mainnet | Check response when changing the network of the node from Sepolia Testnet to Ethereum Mainnet |
| ENP-NS-06 | Change Sepolia Testnet to Holesky Testnet | Check response when changing the network of the node from Sepolia Testnet to Holesky Testnet |
| ENP-NS-07 | Change Sepolia Testnet to Goerli Testnet | Check response when changing the network of the node from Sepolia Testnet to Goerli Testnet |
| ENP-NS-08 | Change Sepolia Testnet to Gnosis Mainnet | Check response when changing the network of the node from Sepolia Testnet to Gnosis Mainnet |
| ENP-NS-09 | Change Goerli Testnet to Ethereum Mainnet | Check response when changing the network of the node from Goerli Testnet to Ethereum Mainnet |
| ENP-NS-10 | Change Goerli Testnet to Holesky Testnet | Check response when changing the network of the node from Goerli Testnet to Holesky Testnet |
| ENP-NS-11 | Change Goerli Testnet to Sepolia Testnet | Check response when changing the network of the node from Goerli Testnet to Sepolia Testnet |
| ENP-NS-12 | Change Goerli Testnet to Gnosis Mainnet | Check response when changing the network of the node from Goerli Testnet to Gnosis Mainnet |
| ENP-NS-13 | Change Holesky Testnet to Ethereum Mainnet | Check response when changing the network of the node from Holesky Testnet to Ethereum Mainnet |
| ENP-NS-14 | Change Holesky Testnet to Goerli Testnet | Check response when changing the network of the node from Holesky Testnet to Goerli Testnet |
| ENP-NS-15 | Change Holesky Testnet to Sepolia Testnet | Check response when changing the network of the node from Holesky Testnet to Sepolia Testnet |
| ENP-NS-16 | Change Holesky Testnet to Gnosis Mainnet | Check response when changing the network of the node from Holesky Testnet to Gnosis Mainnet |
| ENP-NS-17 | Change Gnosis Mainnet to Ethereum Mainnet | Check response when changing the network of the node from Gnosis Mainnet to Ethereum Mainnet |
| ENP-NS-18 | Change Gnosis Mainnet to Holesky Testnet | Check response when changing the network of the node from Gnosis Mainnet to Ethereum Mainnet |
| ENP-NS-19 | Change Gnosis Mainnet to Goerli Testnet | Check response when changing the network of the node from Gnosis Mainnet to Ethereum Mainnet |
| ENP-NS-20 | Change Gnosis Mainnet to Sepolia Testnet | Check response when changing the network of the node from Gnosis Mainnet to Sepolia Testnet |

### Nuke Node

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| ENP-NK-01 | Nuke your node | Check response when nuking the Node |
| ENP-NK-02 | Log Dump Button before Nuking Node | Check response of the dump logs before nuking the Node |

<br>
<br>


## Misc.

![image12345678901](https://github.com/stereum-dev/ethereum-node/assets/82385103/f3465dd6-600e-408e-8ff9-de7c94ca1b4e)


### Modals

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| MISC-MD-01 | Grafana Modal - Open in Browser | Check response when clicking "Open in Browser" in the Grafana Modal |
| MISC-MD-02 | Prometheus Modal - Open in Browser | Check response when clicking "Open in Browser" in the Prometheus Modal |
| MISC-MD-03 | SSV Network Modal - Register | Check response when registering a new operator in the SSV Network Modal |
| MISC-MD-04 | SSV Network Modal - Import | Check response when importing an existing operator in the SSV Network Modal |
| MISC-MD-05 | SSV Network Modal - Operator Page | Check response when clicking "Open Operator Page" in the SSV Network Modal |
| MISC-MD-06 | SSV Network - Grafana Dashboard | Check response when clicking "SSV Network - Grafana Dashboard" in the SSV Network Modal |
| MISC-MD-07 | MEV Boost Modal - Adding / Removing Relays | Check response when modifying the used relays in the MEV Boost Modal |
| MISC-MD-08 | MEV Boost Relay List - Ethereum Mainnet | Check response of the displayed Relays when accessing the MEV Modal for the Ethereum Mainnet |
| MISC-MD-09 | MEV Boost Relay List - Goerli Testnet | Check response of the displayed Relays when accessing the MEV Modal for the Goerli Testnet |
| MISC-MD-10 | MEV Boost Relay List - Sepolia Testnet | Check response of the displayed Relays when accessing the MEV Modal for the Sepolia Testnet |
| MISC-MD-11 | MEV Boost Relay List - Holesky Testnet | Check response of the displayed Relays when accessing the MEV Modal for the Holesky Testnet |
| MISC-MD-12 | MEV Boost Relay List - Gnosis Mainnet | Check response of the displayed Relays when accessing the MEV Modal for the Gnosis Mainnet |


<br>
<br>

## Control Page

![image1234](https://github.com/stereum-dev/ethereum-node/assets/82385103/5eec0698-9c15-417d-b654-d3f2bc1a038f)

### Left Client Menu

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| COP-CM-01 | Turn Client On/Off | Check response when turning a service on/off in the Control Page |
| COP-CM-02 | Open Settings | Check response when entering the settings in the Control Page |

### Dashboard

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| COP-DB-01 | Machine Name Display | Check response of Machine Name Display |
| COP-DB-02 | Storage Volume Display | Check response of Storage Volume Display |
| COP-DB-03 | Storage Display | Check response of Storage Display |
| COP-DB-04 | Disk Speed Display | Check response of Disk Speed Display |
| COP-DB-05 | CPU Display | Check response of CPU Display |
| COP-DB-06 | RAM Display | Check response of RAM Display |
| COP-DB-07 | Current Epoch/Current Slot Display | Check response of Current Epoch/Current Slot Display |
| COP-DB-08 | Network Display | Check response of Network Display |
| COP-DB-09 | Node Display | Check response of Node Display |
| COP-DB-10 | Sync Status Display | Check response of Sync Status Display |
| COP-DB-11 | Peer Network Display | Check response of Peer Network Display |
| COP-DB-12 | Open Ports Display | Check response of Open Ports Display |
| COP-DB-13 | Finalized Epoch & Reward Display | Check response of Finalized Epoch & Reward Display |
| COP-DB-14 | Staking Display | Check response of Staking Display |
| COP-DB-15 | Open & Copy RPC Endpoint | Check response when opening the RPC Endpoint & copying it via the button |
| COP-DB-16 | Open & Copy WS Endpoint | Check response when opening the WS Endpoint & copying it via the button |
| COP-DB-17 | Open & Copy DATA-API | Check response when opening the DATA API & copying it via the button |

### Control Page Alerts 

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| COP-AN-01 | Block Fee Recipient - Alert | Check response of the Block Fee Recipient Alert on the Control Page when Alert Conditions are met |
| COP-AN-01a | Block Fee Recipient - Alert - Navigation | Check response of the Block Fee Recipient Alert on the Control Page when Alert Conditions are met & clicked |
| COP-AN-02 | Available Disk Space - Alert | Check response of the Storage Size Alert on the Control Page when Alert Conditions are met |
| COP-AN-02a | Available Disk Space - Alert - Navigation | Check response of the Storage Size Alert on the Control Page when Alert Conditions are met & clicked |
| COP-AN-03 | CPU Usage - Alert | Check response of the CPU Usage Alert on the Control Page when Alert Conditions are met |
| COP-AN-03a | CPU Usage - Alert - Navigation | Check response of the CPU Usage Alert on the Control Page when Alert Conditions are met & clicked |
| COP-AN-04 | RAM Usage - Alert | Check response of the RAM Usage Alert on the Control Page when Alert Conditions are met |
| COP-AN-04a | RAM Usage - Alert - Navigation | Check response of the RAM Usage Alert on the Control Page when Alert Conditions are met & clicked |
| COP-AN-05 | Sync Error - Alert | Check response of the Sync Error Alert on the Control Page when Alert Conditions are met |
| COP-AN-05a | Sync Error - Alert - Navigation | Check response of the Sync Error Alert on the Control Page when Alert Conditions are met & clicked |
| COP-AN-06 | Task Manager Error - Alert | Check response of the Task Manager Error Alert on the Control Page when a task fails |
| COP-AN-06a | Task Manager Error - Alert - Navigation | Check response of the Task Manager Error Alert on the Control Page when a task fails & clicked |


<br>

## Staking Page

![image12345](https://github.com/stereum-dev/ethereum-node/assets/82385103/41834665-0859-4479-9eb3-9d895dc1b1ec)


### Validator Key Import

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| STA-01 | Trigger Doppelganger Protection | Check response when fulfilling the condition of double importing one validator key on two different machines to trigger the doppelganger protection |
| STA-02 | Import with Slashing Protection Database | Check response when importing a validator key with a slashing protection database |
| STA-03 | Prysm VC Validator Import | Check response when importing a validator key into Prysm Validator Client |
| STA-04 | Lighthouse VC Validator Import | Check response when importing a validator key into Lighthouse Validator Client |
| STA-05 | Teku VC Validator Import | Check response when importing a validator key into Teku Validator Client |
| STA-06 | Nimbus VC Validator Import | Check response when importing a validator key into Nimbus Validator Client |
| STA-07 | Lodestar VC Validator Import | Check response when importing a validator key into Lodestar Validator Client |

### Validator Key List

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| STA-VKL-01 | Validator Key Public Key Display | Check response of the Validator Key Public Key display in the Validator Key List |
| STA-VKL-02 | Validator Client Service Display | Check response of the Validator Client Service display in the Validator Key List |
| STA-VKL-03 | Active Since Display | Check response of the Active Since display in the Validator Key List |
| STA-VKL-04 | Key Status Display | Check response of the Key Status display in the Validator Key List |
| STA-VKL-05 | Balance Display | Check response of the Balance display in the Validator Key List |
| STA-VKL-06 | Multiple Validator Client - Key List Filter | Check response of the key list filter on the staking page when accessing the staking page having multiple validator clients installed |
| STA-VKL-07 | Multiple Validator Client - Key List Filter - Switch Client | Check response of the key list filter on the staking page when switching between multiple validator clients |
| STA-VKL-08 | Multiple Validator Client - Key List Filter - Web3Signer | Check response of the key list filter on the staking page when having additionally to a validator client a Web3Signer installed |

### Validator Key Commands

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| STA-VKC-01 | Copy Public Key Commands | Check response of the Copy Public Key command |
| STA-VKC-02 | Naming Validator Key Command | Check response of the Naming Validator Key Command |
| STA-VKC-03 | Block Fee Recipient Commands | Check response of the Block Fee Recipient Commands |
| STA-VKC-04 | Remove Validator Key Command | Check response of the Remove Validator Key Command |
| STA-VKC-05 | Exit & Withdraw Command | Check response of the Exit & Withdraw Command |

### Validator Client Commands

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| STA-VCC-01 | Validator Client - Status Display | Check response of the Validator Client status display on the Staking page |
| STA-VCC-02 | Validator Client - Imported Key Count Display | Check response of the Validator Client Imported Key Count display on the Staking page |
| STA-VCC-03 | Prysm VC Validator Commands - Graffiti | Check response when using the validator command to change Graffiti for the Prysm Validator Client |
| STA-VCC-04 | Prysm VC Validator Commands - Graffiti | Check response when using the validator command to change Graffiti for the Prysm Validator Client |
| STA-VCC-05 | Prysm VC Validator Commands - Remove All Keys | Check response when using the validator command to remove all key from the Prysm Validator Client |
| STA-VCC-06 | Prysm VC Validator Commands - Exit & Withdraw All Keys | Check response when using the validator command to exit & withdraw all keys from the Prysm Validator Client |
| STA-VCC-07 | Lighthouse VC Validator Commands - Graffiti | Check response when using the validator command to change Graffiti for the Lighthouse Validator Client |
| STA-VCC-08 | Lighthouse VC Validator Commands - Remove All Keys | Check response when using the validator command to remove all key from the Lighthouse Validator Client |
| STA-VCC-09 | Lighthouse VC Validator Commands - Exit & Withdraw All Keys | Check response when using the validator command to exit & withdraw all keys from the Lighthouse Validator Client |
| STA-VCC-10 | Teku VC Validator Commands - Graffiti | Check response when using the validator command to change Graffiti for the Teku Validator Client |
| STA-VCC-11 | Teku VC Validator Commands - Remove All Keys | Check response when using the validator command to remove all key from the Teku Validator Client |
| STA-VCC-12 | Teku VC Validator Commands - Exit & Withdraw All Keys | Check response when using the validator command to exit & withdraw all keys from the Teku Validator Client |
| STA-VCC-13 | Nimbus VC Validator Commands - Graffiti | Check response when using the validator command to change Graffiti for the Nimbus Validator Client |
| STA-VCC-14 | Nimbus VC Validator Commands - Remove All Keys | Check response when using the validator command to remove all key from the Nimbus Validator Client |
| STA-VCC-15 | Nimbus VC Validator Commands - Exit & Withdraw All Keys | Check response when using the validator command to exit & withdraw all keys from the Nimbus Validator Client |
| STA-VCC-16 | Lodestar VC Validator Commands - Graffiti | Check response when using the validator command to change Graffiti for the Lodestar Validator Client |
| STA-VCC-17 | Lodestar VC Validator Commands - Remove All Keys | Check response when using the validator command to remove all key from the Lodestar Validator Client |
| STA-VCC-18 | Lodestar VC Validator Commands - Exit & Withdraw All Keys | Check response when using the validator command to exit & withdraw all keys from the Lodestar Validator Client |

### Web3Signer Validator Client Commands

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| WEB-VCC-01 | Web3Signer - Validator Import | Check response when importing a validator into the Web3Signer |
| WEB-VCC-02 | Web3Signer - "Prysm VC" - Remote Key Import | Check response when using the validator command to import all remote keys from the local Web3Signer for the Prysm Validator Client |
| WEB-VCC-03 | Web3Signer - "Lighthouse VC" - Remote Key Import | Check response when using the validator command to import all remote keys from the local Web3Signer for the Lighthouse Validator Client |
| WEB-VCC-04 | Web3Signer - "Teku VC" - Remote Key Import | Check response when using the validator command to import all remote keys from the local Web3Signer for the Teku Validator Client |
| WEB-VCC-05 | Web3Signer - "Nimbus VC" - Remote Key Import | Check response when using the validator command to import all remote keys from the local Web3Signer for the Nimbus Validator Client |
| WEB-VCC-06 | Web3Signer - "Lodestar VC" - Remote Key Import | Check response when using the validator command to import all remote keys from the local Web3Signer for the Lodestar Validator Client |

### Validator Rewards Display

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| STA-VC-REW-01 | Epoch / Slot / Index Display | Check response of the Epoch / Slot / Index display |
| STA-VC-REW-02 | Total Keys Display | Check response of the Total Keys display |
| STA-VC-REW-03 | Total Balance Display | Check response of the Total Balance display |
| STA-VC-REW-04 | Attestation Rewards | Check response of the Attestation Rewards Display |
| STA-VC-REW-05 | Block Production Rewards | Check response of the Block Production Rewards Display |
| STA-VC-REW-06 | Sync Committee Rewards | Check response of the Sync Committee Rewards Display |

### Validator Duty Display

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| STA-VC-DUTY-01 | Epoch / Index Display | Check response of the Validator Duty Display for Epoch & Index |
| STA-VC-DUTY-02 | Sync Committee | Check response of the Validator Duty Display for Attestations |
| STA-VC-DUTY-03 | Block Production | Check response of the Validator Duty Display for Block Production |
| STA-VC-DUTY-04 | Selected Client Displayed | Check response of the selected client displayed in the Validator Duty Display |
| STA-VC-DUTY-05 | Selected Client Displayed on Change | Check response of the selected client displayed in the Validator Duty Display when changing the client |

### Staking List Commands

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| STA-LIS-CO-01 | Validator Grouping - Empty Name | Check response of the Validator Grouping process when attempting it choosing an empty group name |
| STA-LIS-CO-02 | Validator Grouping - Valid Name | Check response of the Validator Grouping process when attempting it choosing a valid group name |
| STA-LIS-CO-03 | Validator Grouping - Invalid Name | Check response of the Validator Grouping process when attempting it choosing a invalid group name |
| STA-LIS-CO-04 | Validator Grouping - New Group for singular key | Check response of the Validator Grouping button when adding one singular key to a group |
| STA-LIS-CO-05 | Validator Grouping - New Group for multiple keys | Check response of the Validator Grouping button when adding multiple keys to a group |
| STA-LIS-CO-06 | Validator Grouping - Open Existing Group | Check response when opening an existing group |
| STA-LIS-CO-07 | Validator Grouping - Rename Existing Group | Check response when renaming an existing group |
| STA-LIS-CO-08 | Validator Grouping - Remove Existing Group | Check response when removing an existing group |
| STA-LIS-CO-09 | Filter & Search | Check response of the Filter & Search button |
| STA-LIS-CO-10 | Show / Hide Custom Names | Check response of the Show / Hide Custom Names button |

<br>

## "Help" - Modal

![image123456](https://github.com/stereum-dev/ethereum-node/assets/82385103/876250d8-e694-4478-8fe1-7eda0374b09e)

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| HELP-01 | Help - Discord         | Check response of the Help modal "Discord" button |
| HELP-02 | Help - Bug Report      | Check response of the Help modal "Bug Report" button |
| HELP-03 | Help - Docs - Ethereum | Check response of the Help modal "Documentation" button for Ethereum |
| HELP-04 | Help - Docs - Gnosis   | Check response of the Help modal "Documentation" button for Gnosis |

<br>

## "Notification Channel" Modal

![image1234567](https://github.com/stereum-dev/ethereum-node/assets/82385103/97c2f418-d55c-474e-b884-d97f7209f32a)

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------||
| NOTI-01 | Stereum Node Monitor (Mobile App) QR Code Generation | Check response of the QR Code generation of the Stereum Node Monitor modal |
| NOTI-02 | Stereum Node Monitor (Mobile App) Connection   | Check response of connecting the Stereum Node Monitor Mobile App via the QR Code |
| NOTI-03 | Beaconcha.in Monitoring Mobile App Connection | Check response when connecting a running node via the notification modal with the beaconcha.in account |

<br>

## Update Panel

![image12345678](https://github.com/stereum-dev/ethereum-node/assets/82385103/4e6492ae-fa7a-41da-a930-1cb1e3845a3e)

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| UPD-01  | Server OS Update Display         | Check response of the Server OS Update when a new update is available |
| UPD-02  | Server OS Updates Download       | Check response of the Server OS Update when updating the node |
| UPD-03  | Launcher Updates Display         | Check response of the Launcher Update when a new update is available |
| UPD-04  | Launcher Updates Download        | Check response of the Launcher Update when updating the node |
| UPD-05  | Node Updates Display             | Check response of the Node Update Display when a new update is available |
| UPD-06  | Node Updates Download            | Check response of the Node Update when updating the node |
| UPD-07  | Plug In Update Display           | Check response of the Plug In Update List when a new update is available |
| UPD-08  | Plug In Update Download          | Check response of updating a singular service |
| UPD-09  | Download All PlugIns            | Check response of updating all services via the "Update All" button |

<br>

## Stereum Settings

![image123456789](https://github.com/stereum-dev/ethereum-node/assets/82385103/b59e3d4d-485a-469e-99b2-1862ee3fc5b0)

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| STE-SET-01 | Language Selection | Check response when changing the language in the Stereum Settings |
| STE-SET-02 | Open Credits & Check "Developer" | Check response when accessing the "Developer" Credits |
| STE-SET-03 | Open Credits & Check "Testers" | Check response when accessing the "Testers" Credits |

<br>

## Log Out

![image1234567890](https://github.com/stereum-dev/ethereum-node/assets/82385103/8cc92ff0-82ab-4827-b9e0-895b0f063345)

| ID     | Category                              | Description                                                                                       |
|--------|---------------------------------------|---------------------------------------------------------------------------------------------------|
| LOG-01  | Log out of Stereum         | Check response when logging out of Stereum |
| LOG-02  | Cancel button              | Check response when clicking on the cancel button during the log in |

