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

Stop the GNS

`bin/gpServer.sh -DgigapaxosConfig=conf/gnsserver.1local.properties stop all`

# Measuring account creation capacity

Measure the basic account creation capacity using the following command.

`ant -Dtest=BasicAccountCreationCapacityTest runtest`

Measure the account creation capacity where all accounts share same keypair using the following command.

`ant -Dtest=SingleKeyPairAccountCreationCapacityTest runtest`

In both capacity measurement tests, the measurement starts from 1 account GUID/s and the request load increases till the capacity is reached.

The tests are in files [BasicAccountCreationCapacityTest](https://github.com/ayadavumass/GNS/blob/1BillionGUIDsV2/test/edu/umass/cs/gnsclient/client/singletests/BasicAccountCreationCapacityTest.java) and [SingleKeyPairAccountCreationCapacityTest](https://github.com/ayadavumass/GNS/blob/1BillionGUIDsV2/test/edu/umass/cs/gnsclient/client/singletests/SingleKeyPairAccountCreationCapacityTest.java) respectively.

conf/capacityTest.properties contains the config properties for the above capacity tests. `PROBE_INIT_LOAD=1` can  be changed in the file to start the capacity tests with a higher request load.