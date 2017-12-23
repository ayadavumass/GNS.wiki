Prerequisites: `JRE1.8+`, `bash`, `mongodb` (optional).

# Obtaining GNS

1. Clone the GNS repository.

`git clone https://github.com/ayadavumass/GNS.git`

2. Switch to `1BillionGUIDsV2` branch.

` cd GNS`

`git checkout 1BillionGUIDsV2`

3. Build GNS

`ant jar`

# Running the demo program

1. Start the single node GNS server

`bin/gpServer.sh -DgigapaxosConfig=conf/gnsserver.1local.properties restart all`

2. Start the demo program

`bin/gpClient.sh -DgigapaxosConfig=conf/gnsclient.1local.properties edu.umass.cs.localtesting.NonSelfCertifyingGUIDsTest 100`

The above program does the following:
* The program creates 100 GUIDs with the same key-value pair. 
* The program performs writes and reads to GUIDs by obtaining corresponding guid entries from the local client key DB. 
* The program performs writes and reads to GUIDs by constructing corresponding guid entries using their HRN and the key-value  pair, and thereby not using the local client key DB. 


The changes to the GNS code are [here](https://github.com/MobilityFirst/GNS/compare/master...ayadavumass:1BillionGUIDsV2)


