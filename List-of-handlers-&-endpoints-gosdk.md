List of endpoints that makes requests from `0chain/gosdk` to Miners, Sharders, Chain.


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
          <li> - </li>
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
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/ed1e596b686cafe5204699267aa636bcee7fa5cf/core/transaction/entity.go#L206">SendTransactionSync()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/014599113a000183afc9b01a2372916f146363d4/zcncore/transaction.go#L212">submitTxn()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/ed1e596b686cafe5204699267aa636bcee7fa5cf/zcncore/transaction.go#L512">getTransactionConfirmation()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/ed1e596b686cafe5204699267aa636bcee7fa5cf/core/transaction/entity.go#L233">VerifyTransaction()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </a></li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/ed1e596b686cafe5204699267aa636bcee7fa5cf/zcncore/wallet.go#L655">getBalanceFromSharders()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </a></li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/ed1e596b686cafe5204699267aa636bcee7fa5cf/zcncore/wallet.go#L800">GetLockConfig()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/ed1e596b686cafe5204699267aa636bcee7fa5cf/zcncore/wallet.go#L810">GetLockedTokens()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/ed1e596b686cafe5204699267aa636bcee7fa5cf/zcncore/transaction.go#L675">GetBlockByRound()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/ed1e596b686cafe5204699267aa636bcee7fa5cf/zcncore/transaction.go#L793">getBlockInfoByRound()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/ed1e596b686cafe5204699267aa636bcee7fa5cf/zcncore/transaction.go#L743">GetMagicBlockByNumber()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/ed1e596b686cafe5204699267aa636bcee7fa5cf/zcncore/transaction.go#L562">GetLatestFinalized()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/ed1e596b686cafe5204699267aa636bcee7fa5cf/zcncore/transaction.go#L603">GetLatestFinalizedMagicBlock()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/ed1e596b686cafe5204699267aa636bcee7fa5cf/zcncore/transaction.go#L650">GetChainStats()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
        </ul>
      </td>
    </tr>
    <!--  -->
    <tr>
      <td> separator == more goes between </td>
      <td> ==== </td>
      <td> ==== </td>
      <td> ==== </td>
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
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zcncore/wallet.go#L1144">GetStorageSCConfig()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zboxcore/sdk/sdk.go#L645">GetStorageSCConfig()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zcncore/wallet.go#L1153">GetChallengePoolInfo()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zboxcore/sdk/sdk.go#L593">GetChallengePoolInfo()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zcncore/wallet.go#L1165">GetAllocation()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zboxcore/sdk/sdk.go#L764">GetAllocation()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zboxcore/zboxutil/http.go#L277">NewAllocationRequest()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zcncore/wallet.go#L1177">GetAllocations()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zboxcore/sdk/sdk.go#L795">GetAllocationsForClient()</a></li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zcncore/wallet.go#L1192">GetReadPoolInfo()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zboxcore/sdk/sdk.go#L206">GetReadPoolInfo()</a> to re-check</li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zcncore/wallet.go#L1208">GetStakePoolInfo()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zboxcore/sdk/sdk.go#L351">GetStakePoolInfo()</a> to re-check</li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zcncore/wallet.go#L1220">GetStakePoolUserInfo()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zboxcore/sdk/sdk.go#L384">GetStakePoolUserInfo()</a> to re-check</li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zcncore/wallet.go#L1235">GetBlobbers()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zboxcore/sdk/sdk.go#L680">GetBlobbers()</a> to re-check</li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zcncore/wallet.go#L1245">GetBlobber()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zboxcore/sdk/sdk.go#L709">GetBlobber()</a> to re-check</li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zcncore/wallet.go#L1258">GetWritePoolInfo()</a></li>
          <li><a href="https://github.com/0chain/gosdk/blob/b12cbeabeb8f26e5a4fa7cd945174b41d9936758/zboxcore/sdk/sdk.go#L506">GetWritePoolInfo()</a> to re-check</li>
        </ul>
      </td>
      <!-- handler url -->
      <td>
        <ul>
          <li> - </li>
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