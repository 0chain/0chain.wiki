## Configuring the nodes

1. Use `./docker.local/config/0chain.yaml` to configure the blockchain properties. The default options are set up for running the blockchain fast in development.

1.1) If you want the logs to appear on the console - change `logging.console` from `false` to `true`

1.2) If you want the debug statements in the logs to appear - change `logging.level` from `"info"` to `"debug"`

1.3) If you want to change the block size, set the value of `server_chain.block.size`

1.4) If you want to adjust the network relay time, set the value of `network.relay_time`

**_Note: Remove sharder72 and miner75 from docker.local/config/b0snode2_keys.txt and docker.local/config/b0mnode5_keys.txt respectively if you are joining to the local network._**