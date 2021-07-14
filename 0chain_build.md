## Initialize the Sharder and Miner directories

1. Clone the 0chain repo 

```
git clone https://github.com/0chain/0chain.git
```

‌2. Navigate to 0chain directory

```
cd 0chain
```

3. Run the `init.setup.sh` script located in the `docker.local/bin` directory using the command

```
   ./docker.local/bin/init.setup.sh
```

After running the script you will see the sharder and miner directories populated in `docker.local` folder

4. Lets verify whether the directories exist by navigating to `docker.local` folder and running

```
ls 
```

‌The output should be similar to this:

```
   bin               build.sc_unit_test     docker-clean  miner5    sharder2
   build.base        build.sharder          miner1        miner6    sharder3
   build.genkeys     build.test.multisigsc  miner2        miner7
   build.magicBlock  build.unit_test        miner3        miner8
   build.miner       config                 miner4        sharder1
```
## Setup Network

Setup a network called testnet0 for each of these node containers to talk to each other.

Note: The config file should be providing the IP address of the nodes as per the IP addresses in this network.

``` 
./docker.local/bin/setup_network.sh
```

## Build the miner and sharder containers

1. First build the base containers using the script.(This may take few minutes)

```
./docker.local/bin/build.base.sh
```

Screenshot after successful build:

![img](https://gblobscdn.gitbook.com/assets%2F-MWVCk1eOhyqygYbBmaW%2F-MdP3MFzh-37_wb-3nBx%2F-MdP7IeNUXj5ehCl5B6c%2Fscreenshot%203.PNG?alt=media&token=64a382a5-ebd4-4e74-b558-7a736e799cda)‌

2. Build the sharder containers using

```
./docker.local/bin/build.sharders.sh
```

Screenshot of successful build:

![img](https://gblobscdn.gitbook.com/assets%2F-MWVCk1eOhyqygYbBmaW%2F-MdP3MFzh-37_wb-3nBx%2F-MdP7SR18oJIF6XCwoqO%2Fscreenshot%204.PNG?alt=media&token=ad67b5b8-55a8-4b6c-ae8a-fcfacc15a38c)

3. Build the miner containers using

```
./docker.local/bin/build.miners.sh
```

Screenshot of a successful build

![img](https://gblobscdn.gitbook.com/assets%2F-MWVCk1eOhyqygYbBmaW%2F-MdP3MFzh-37_wb-3nBx%2F-MdP7ZTr_bmh2LyicsjA%2Fscreenshot%205.PNG?alt=media&token=725b1f93-6ced-4083-b392-029f204f995d)



