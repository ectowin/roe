# ROE: Repair-Oriented Encoding for Erasure Codes with Localities

This repository contains the source code and experimental scripts for the paper **"ROE: Repair-Oriented Encoding for Erasure Codes with Localities"**.

ROE is a novel encoding framework designed to minimize cross-rack traffic during both the encoding and repair phases in distributed storage systems.
## 📂 Repository Structure

The repository is organized as follows:

* `prototype/`: 
    * `project/`: Source code for the system modules.
        * `src/coordinator`: Metadata management and global scheduling.
        * `src/datanode`: Data storage nodes.
        * `src/proxy`: Handles client requests and encoding/repair logic.
        * `src/client`: Client interface for testing.
        * `src/ec`: Erasure coding libraries (LRC, PC, RS).
        * `conf/`: Configuration files (e.g., `clusterinfo.xml`, `config.ini`).
    * `tools/`: Python scripts for generating test data and automation (`generator_file.py`, etc.).
    * `scripts/`: Shell scripts for easy deployment and testing.
        * `install_third_party.sh`: Script to install dependencies.
        * `exp.sh`: Main script to run experiments.
        * `check.sh`: Script to verify data integrity or experiment results.

## 🛠️ Prerequisites

### Hardware Requirements
* **OS:** Linux (CentOS 7.9 and later versions recommended)
* **Network:** 1GbE/10GbE network for multi-node testing (or localhost for functional testing).
* **Disk:** Sufficient space for generating dummy data blocks.

### Software Dependencies

* 𝐶𝑀𝑎𝑘𝑒. Version: 3.22.0, along with required dependencies.
* 𝐺𝐶𝐶.Version: 11.1.0, along with required dependencies.
* 𝑔𝑓-𝑐𝑜𝑚𝑝𝑙𝑒𝑡𝑒. https://github.com/ceph/gf-complete.git
* 𝑗𝑒𝑟𝑎𝑠𝑢𝑟𝑒. https://github.com/tsuraan/Jerasure.git
* 𝑦𝑎𝑙𝑎𝑛𝑡𝑖𝑛𝑔𝑙𝑖𝑏𝑠. https://github.com/alibaba/yalantinglibs.git
* 𝑀𝑒𝑚𝑐𝑎𝑐ℎ𝑒𝑑(𝑜𝑝𝑡𝑖𝑜𝑛𝑎𝑙). Used for in-memory data storage, it’s an option. (𝑀𝑒𝑚𝑐𝑎𝑐ℎ𝑒𝑑 1.6.31 and 𝑙𝑖𝑏𝑚𝑒𝑚𝑐𝑎𝑐ℎ𝑒𝑑 1.0.18.)
* 𝑅𝑒𝑑𝑖𝑠(𝑜𝑝𝑡𝑖𝑜𝑛𝑎𝑙). Used for in-memory data storage, it’s an option. (Latest versions of ℎ𝑖𝑟𝑒𝑑𝑖𝑠, 𝑟𝑒𝑑𝑖𝑠-𝑝𝑙𝑢𝑠-𝑝𝑙𝑢𝑠 and 𝑟𝑒𝑑𝑖𝑠 from GitHub.)


## 🚀 Build & Installation

### Install Dependencies

We provide a script to automatically install and configure the required third-party libraries.

```bash
cd prototype
sh install_third_party.sh
```

### Compile the Project

```bash
cd prototype/project
sh compile.sh
```

## ⚙️ Configuration

There are two ways to deploy the rack instance. 
* If there are enough physical nodes, use one node to simulate one rack and constrain the bandwidth inner node and cross node;

* If there are not enough physical nodes, a single node can be used to simulate multiple racks. One node is designated as the network-core node to simulate cross-rack transfer. The definition 𝐼𝐹_𝑆𝐼𝑀𝑈𝐿𝐴𝑇 𝐸_𝐶𝑅𝑂𝑆𝑆_𝐶𝐿𝑈𝑆𝑇𝐸𝑅 in 𝑚𝑒𝑡𝑎𝑑𝑎𝑡𝑎.ℎ file is the switch.

After the deployment scheme is determined, configure the component information of the storage system in 𝑔𝑒𝑛𝑒𝑟𝑎𝑡𝑜𝑟_𝑠ℎ.𝑝𝑦 under the 𝑡𝑜𝑜𝑙𝑠/ directory.

* The number of racks.
* The numberof data-nodes in each rack.
* The address of the proxy.

Then, configure the erasure coding scheme in 𝑐𝑜𝑛𝑓𝑖𝑔.𝑖𝑛𝑖 under the 𝑝𝑟𝑜𝑗𝑒𝑐𝑡/ directory

* System Parameters (config.ini):

    * Modify prototype/project/config.ini to adjust experiment settings:

        * ec_type: Erasure code type (e.g., AZURE_LRC, basic Product Code).

        * block_size: Data block size (default is 1MB).

        * ec_schema: Erasure coding parameters (e.g., k, l, g for LRC / k1, m1, k2, m2 for PC).


## 📊 Run

* Generate xml file for cluster information and shell files for run

```bash
cd tools/
python generator_sh.py
```

* Run in a local node for test

```bash
sh run_proxy_datanode.sh
./project/build/run_coordinator
./project/build/run_client [config_file_name] [number_of_stripes] [number_of_failures_in_a_stripe]
```

* Run in multiple nodes for testbed experiments

    * First edit and run exp.sh with argurement 2 to move necessary files to other nodes.

    * Then
        ```bash
        sh run_server.sh
        sh run_client.sh
        ```
