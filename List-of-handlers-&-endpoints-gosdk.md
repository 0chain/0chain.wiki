List of endpoints that makes requests from `0chain/gosdk` pkg `zcncore` to Miners, Sharders, Chain.


## gosdk calls to Miners
<table>
  <thead>
    <!-- title -->
    <tr>
      <th>Endpoints</th>
      <th>Method</th>
      <th>Client(s) Call</th>
      <th>Handler URL</th>
    </tr>
    <!-- title -->
  </thead>
  <tbody>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/client/put`</td>
      <!-- method -->
      <td>POST</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L453">RegisterToMiners()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/0chain/blob/0fb488c2a7d7e72f70c505b1292f43256e30b41b/code/go/0chain.net/chaincore/client/handler.go#L18">PutClient()</a></li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/client/get`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L509">GetClientDetails()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/staging/code/go/0chain.net/chaincore/client/handler.go#L27">GetClientHandler()</a> </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/transaction/put`</td>
      <!-- method -->
      <td>POST</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/transaction.go#L212">submitTxn()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/staging/code/go/0chain.net/chaincore/chain/handler.go#L1205"> PutTransaction()</a> </li>
        </ul>
      </td>
    </tr>
    <!--  -->
  </tbody>
</table>

## gosdk calls to Sharders
<table>
  <thead>
    <!-- title -->
    <tr>
      <th>Endpoints</th>
      <th>Method</th>
      <th>Client(s) Call</th>
      <th>Handler URL</th>
    </tr>
    <!-- title -->
  </thead>
  <tbody>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/transaction/get/confirmation?hash=`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/transaction.go#L500">getTransactionConfirmation()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/15b1511a03e10fa38c8a55fd4a12ab71e627f2b4/code/go/0chain.net/sharder/handler_main.go#L16"> TransactionConfirmationHandler() </a></li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/client/get/balance?client_id=`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L602">getBalanceFromSharders()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/15b1511a03e10fa38c8a55fd4a12ab71e627f2b4/code/go/0chain.net/chaincore/chain/state_handler.go#L104"> GetBalanceHandler() </a></li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/` + InterestPoolSmartContractAddress + `/getLockConfig`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L747">GetLockConfig()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/15b1511a03e10fa38c8a55fd4a12ab71e627f2b4/code/go/0chain.net/smartcontract/interestpoolsc/handler.go#L61"> getLockConfig() </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/` + InterestPoolSmartContractAddress + `/getPoolsStats?client_id=`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L757">GetLockedTokens()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/15b1511a03e10fa38c8a55fd4a12ab71e627f2b4/code/go/0chain.net/smartcontract/interestpoolsc/handler.go#L29">getPoolsStats() </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/block/get?`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/transaction.go#L663">GetBlockByRound()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/transaction.go#L781">getBlockInfoByRound()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/15b1511a03e10fa38c8a55fd4a12ab71e627f2b4/code/go/0chain.net/sharder/handler.go#L32"> BlockHandler()</a> </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/block/magic/get?`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/transaction.go#L731">GetMagicBlockByNumber()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/15b1511a03e10fa38c8a55fd4a12ab71e627f2b4/code/go/0chain.net/sharder/handler.go#L87"> MagicBlockHandler()</a> </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/block/get/latest_finalized`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/transaction.go#L550">GetLatestFinalized()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/783a3c5ded55d1be443b9aa8d581e4d9a8abfe01/code/go/0chain.net/chaincore/chain/handler.go#L48"> LatestFinalizedBlockHandler()</li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/block/get/latest_finalized_magic_block`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/transaction.go#L591">GetLatestFinalizedMagicBlock()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/783a3c5ded55d1be443b9aa8d581e4d9a8abfe01/code/go/0chain.net/chaincore/chain/handler_main.go#L17"> LatestFinalizedMagicBlockHandler() </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/chain/get/stats`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/transaction.go#L638">GetChainStats()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/15b1511a03e10fa38c8a55fd4a12ab71e627f2b4/code/go/0chain.net/sharder/handler.go#L108">ChainStatsHandler()</a> </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <td style='text-align:center; vertical-align:middle'> = </td>
      <td style='text-align:center; vertical-align:middle'> = </td>
      <td style='text-align:center; vertical-align:middle'> = </td>
      <td style='text-align:center; vertical-align:middle'> = </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/` + VestingSmartContractAddress + `/getConfig`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L937">GetVestingSCConfig()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/15b1511a03e10fa38c8a55fd4a12ab71e627f2b4/code/go/0chain.net/smartcontract/vestingsc/config.go#L235">getConfigHandler() </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/` + VestingSmartContractAddress + `/getPoolInfo`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L902">GetVestingPoolInfo()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/vestingsc/vesting.go#L835">getPoolInfoHandler() </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/` + VestingSmartContractAddress + `/getClientPools`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L916">GetVestingClientList()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/vestingsc/list.go#L148">getClientPoolsHandler() </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <td style='text-align:center; vertical-align:middle'> = </td>
      <td style='text-align:center; vertical-align:middle'> = </td>
      <td style='text-align:center; vertical-align:middle'> = </td>
      <td style='text-align:center; vertical-align:middle'> = </td>
    </tr>
    <!--  -->
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/` + MinerSmartContractAddress + `/nodeStat`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L994">GetMinerSCNodeInfo()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/minersc/handler.go#L173">nodeStatHandler() </a> </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/` + MinerSmartContractAddress + `/nodePoolStat`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L1006">GetMinerSCNodePool()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/minersc/handler.go#L189">nodePoolStatHandler() </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/` + MinerSmartContractAddress + `/configs`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L1070">GetMinerSCConfig()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/minersc/handler.go#L214">configHandler() </a> </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/` + MinerSmartContractAddress + `/getUserPools`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L1032">GetMinerSCUserInfo()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/minersc/handler.go#L24">GetUserPoolsHandler()</a> </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/` + MinerSmartContractAddress + `/getMinerList`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L975">GetMiners()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/minersc/handler.go#L78">GetMinerListHandler()</li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/` + MinerSmartContractAddress + `/getSharderList`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L985">GetSharders()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/minersc/handler.go#L88">GetSharderListHandler()</a> </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <td style='text-align:center; vertical-align:middle'> = </td>
      <td style='text-align:center; vertical-align:middle'> = </td>
      <td style='text-align:center; vertical-align:middle'> = </td>
      <td style='text-align:center; vertical-align:middle'> = </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/" + StorageSmartContractAddress + "/getConfig"`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L1083">GetStorageSCConfig()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/storagesc/config.go#L504"> getConfigHandler() </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/" + StorageSmartContractAddress + "/getChallengePoolStat"`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L1093">GetChallengePoolInfo()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/storagesc/challengepool.go#L250">getChallengePoolStatHandler() </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/" + StorageSmartContractAddress + "/allocation"`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L1105">GetAllocation()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href = "https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/storagesc/handler.go#L122">AllocationStatsHandler()</a> </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/" + StorageSmartContractAddress + "/allocations"`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L1117">GetAllocations()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/storagesc/handler.go#L50">GetAllocationsHandler() </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/" + StorageSmartContractAddress + "/getReadPoolStat"`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L1132">GetReadPoolInfo()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/storagesc/readpool.go#L556">getReadPoolStatHandler() </a></li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/" + StorageSmartContractAddress + "/getStakePoolStat"`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L1148">GetStakePoolInfo()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/storagesc/stakepool.go#L1142">getStakePoolStatHandler() </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/" + StorageSmartContractAddress + "/getUserStakePoolStat"`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L1160">GetStakePoolUserInfo()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/storagesc/stakepool.go#L1173">getUserStakePoolStat() </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/" + StorageSmartContractAddress + "/getblobbers"`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L1175">GetBlobbers()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/storagesc/handler.go#L40">GetBlobbersHandler()</a> </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/" + StorageSmartContractAddress + "/getBlobber"`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L1185">GetBlobber()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/storagesc/handler.go#L21">GetBlobberHandler</a> </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <!-- enpoint -->
      <td>`/v1/screst/" + StorageSmartContractAddress + "/getWritePoolStat"`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/wallet.go#L1198">GetWritePoolInfo()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> <a href="https://github.com/0chain/0chain/blob/c0603a1d5836811f96da9eb664b1581cb42fa065/code/go/0chain.net/smartcontract/storagesc/writepool.go#L496">getWritePoolStatHandler()</a> </li>
        </ul>
      </td>
    </tr>
    <!--  -->
  </tbody>
</table>

## gosdk calls to Chain
<table>
  <thead>
    <!-- title -->
    <tr>
      <th>Endpoints</th>
      <th>Method</th>
      <th>Client(s) Call</th>
      <th>Handler URL</th>
    </tr>
    <!-- title -->
  </thead>
  <tbody>
    <tr>
      <!-- enpoint -->
      <td>`/v1/exampe/endpoint`</td>
      <!-- method -->
      <td>GET</td>
      <!-- client calls -->
      <td>
        <ul>
          <li><a href="#FuncURL">FuncName()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li><a href="#HandlerURL">HandlerName()</a></li>
        </ul>
      </td>
    </tr>
    <!--  -->
  </tbody>
</table>

--- 
### Template
to make new row use:
```html
<tr>
  <!-- enpoint -->
  <td>`/v1/exampe/endpoint`</td>
  <!-- method -->
  <td>GET</td>
  <!-- client calls -->
  <td>
    <ul>
      <li><a href="#FuncURL">FuncName()</a></li>
    </ul>
  </td>
  <!-- handler url -->
  <td>
    <ul>
      <li><a href="#HandlerURL">HandlerName()</a></li>
    </ul>
  </td>
</tr>
```