# Zama Protocol Registry — mainnet

> Generated from the Zama Protocol registry. **Do not edit by hand** — see `README.md`.

## BSC (`bsc`)

### Token

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `ZAMA_OFT_BNB` | `layerzero_oft` | [`0x6907A5986C4950Bdaf2F81828Ec0737ce787519f`](https://bscscan.com/address/0x6907A5986C4950Bdaf2F81828Ec0737ce787519f) | — |

### Governance

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `BNB_OFT_SAFE` | `gnosis_safe` | [`0xa40939fDe3883D2e7Cd5C32f53AB241804d2779B`](https://bscscan.com/address/0xa40939fDe3883D2e7Cd5C32f53AB241804d2779B) | Only owns ZAMA_OFT_BNB. |
| `BSC_DAO` | `aragon_dao` | [`0x0b34DBdC20faD4ba72bEc8Db7C9B9B6B5831fb27`](https://bscscan.com/address/0x0b34DBdC20faD4ba72bEc8Db7C9B9B6B5831fb27) | Aragon governance DAO on BSC. |
| `BSC_MULTISIG` | `aragon_multisig_plugin` | [`0x2D8600d67c5d89115aA17698D80875a899BA644c`](https://bscscan.com/address/0x2D8600d67c5d89115aA17698D80875a899BA644c) | Has execution permission on BSC_DAO. |

### Pausing

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `BSC_PAUSER_SET_HOST` | `pauser_set` | [`0xdAB627aD1163E9494d62a37643DEc8AAA5a8C3D6`](https://bscscan.com/address/0xdAB627aD1163E9494d62a37643DEc8AAA5a8C3D6) | Controls pausers for BSC_ACL_HOST |

### FHEVM Protocol

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `BSC_ACL_HOST` | `fhevm_acl` | [`0xf54F39596A0CADd7b6f3611053e710CC334f5bc9`](https://bscscan.com/address/0xf54F39596A0CADd7b6f3611053e710CC334f5bc9) | Owned by the deployer EOA until ownership is transferred. |
| `BSC_CONFIDENTIAL_BRIDGE` | `fhevm_confidential_bridge` | [`0x5ca9f17d67e2Ab6189Cf50b112732331968725eD`](https://bscscan.com/address/0x5ca9f17d67e2Ab6189Cf50b112732331968725eD) | — |
| `BSC_FHEVM_EXECUTOR` | `fhevm_executor` | [`0x2bD8708Aab9DE5D65f52E351893878e4D6a0db25`](https://bscscan.com/address/0x2bD8708Aab9DE5D65f52E351893878e4D6a0db25) | — |
| `BSC_HCU_LIMIT` | `fhevm_hcu_limit` | [`0x583C297C7A03F2Ed75fA66116CE4765CCe5A4A27`](https://bscscan.com/address/0x583C297C7A03F2Ed75fA66116CE4765CCe5A4A27) | — |
| `BSC_INPUT_VERIFIER` | `fhevm_verifier` | [`0x0F2F81FCE830d920B83fF67BA0b3CB2F1eD05104`](https://bscscan.com/address/0x0F2F81FCE830d920B83fF67BA0b3CB2F1eD05104) | — |
| `BSC_KMS_VERIFIER` | `fhevm_kms_verifier` | [`0x38956e8Cf7Fd93C1EC70740b14Ba81CB75cFa06F`](https://bscscan.com/address/0x38956e8Cf7Fd93C1EC70740b14Ba81CB75cFa06F) | — |
| `BSC_PROTOCOL_CONFIG` | `fhevm_protocol_config` | [`0xe66Ce856Eb5206237b3F5e6bC33B76aeEE05D839`](https://bscscan.com/address/0xe66Ce856Eb5206237b3F5e6bC33B76aeEE05D839) | — |

## Ethereum (`ethereum`)

### Token

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `ZAMA_OFT_ADAPTER` | `layerzero_oft_adapter` | [`0xa798B04149e7a61cc95B7D114AD420e8969eA268`](https://eth.blockscout.com/address/0xa798B04149e7a61cc95B7D114AD420e8969eA268) | — |
| `ZAMA_TOKEN` | `erc20` | [`0xA12CC123ba206d4031D1c7f6223D1C2Ec249f4f3`](https://eth.blockscout.com/address/0xA12CC123ba206d4031D1c7f6223D1C2Ec249f4f3) | — |

### Wrappers registry

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `TOKEN_WRAPPER_REGISTRY` | `token_wrapper_registry` | [`0xeb5015fF021DB115aCe010f23F55C2591059bBA0`](https://eth.blockscout.com/address/0xeb5015fF021DB115aCe010f23F55C2591059bBA0) | — |

### Confidential tokens

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `CONFIDENTIAL_ARMCWBTC` | `confidential_wrapper` | [`0xF921A5B0634f4236B21A4e948317abf9a2E86B6f`](https://eth.blockscout.com/address/0xF921A5B0634f4236B21A4e948317abf9a2E86B6f) | carmcWBTC. |
| `CONFIDENTIAL_ARMUSDCP` | `confidential_wrapper` | [`0x2ebBd099f66b0ca94DD82B4c06fe3eEf6AFf853c`](https://eth.blockscout.com/address/0x2ebBd099f66b0ca94DD82B4c06fe3eEf6AFf853c) | carmUSDCp. |
| `CONFIDENTIAL_ARMUSDCS` | `confidential_wrapper` | [`0x77F8207ee451441336538bA07a2F425780dED8DB`](https://eth.blockscout.com/address/0x77F8207ee451441336538bA07a2F425780dED8DB) | carmUSDCs. |
| `CONFIDENTIAL_ARMUSDTP` | `confidential_wrapper` | [`0x63a60aCC304b84eF829b263f28e7b636Bf77d45A`](https://eth.blockscout.com/address/0x63a60aCC304b84eF829b263f28e7b636Bf77d45A) | carmUSDTp. |
| `CONFIDENTIAL_ARMUSDTS` | `confidential_wrapper` | [`0xbaC6DeDf2C10D6D381F9DBd9EFd69D93FfCef50B`](https://eth.blockscout.com/address/0xbaC6DeDf2C10D6D381F9DBd9EFd69D93FfCef50B) | carmUSDTs. |
| `CONFIDENTIAL_AUSD` | `confidential_wrapper` | [`0xEa9A15A29DD180c40442142CaeEfC491d37bfDB2`](https://eth.blockscout.com/address/0xEa9A15A29DD180c40442142CaeEfC491d37bfDB2) | cAUSD. |
| `CONFIDENTIAL_BBQTGBP` | `confidential_wrapper` | [`0xBA4cFF6ED6F7Cb2A58776dECa4E984b498446762`](https://eth.blockscout.com/address/0xBA4cFF6ED6F7Cb2A58776dECa4E984b498446762) | cbbqTGBP. |
| `CONFIDENTIAL_BBQUSDC` | `confidential_wrapper` | [`0x501b014f86a73A7199E00cB31C0e9565Ac51e51B`](https://eth.blockscout.com/address/0x501b014f86a73A7199E00cB31C0e9565Ac51e51B) | cbbqUSDC. |
| `CONFIDENTIAL_BBQUSDT` | `confidential_wrapper` | [`0x80Ae7dbCe3c1696d3eeD04Ec8348c3C432322273`](https://eth.blockscout.com/address/0x80Ae7dbCe3c1696d3eeD04Ec8348c3C432322273) | cbbqUSDT. |
| `CONFIDENTIAL_BRON` | `confidential_wrapper` | [`0x85dE671c3bec1aDeD752c3Cea943521181C826bc`](https://eth.blockscout.com/address/0x85dE671c3bec1aDeD752c3Cea943521181C826bc) | cBRON. |
| `CONFIDENTIAL_EEARN` | `confidential_wrapper` | [`0xCB3435eB17c3E78c79DF5896462fb85DFe640cd5`](https://eth.blockscout.com/address/0xCB3435eB17c3E78c79DF5896462fb85DFe640cd5) | ceEARN. |
| `CONFIDENTIAL_FAUSDE` | `confidential_wrapper` | [`0x76A3f985315aAc9789Cb5BF8A5bb83BFF55FD5a6`](https://eth.blockscout.com/address/0x76A3f985315aAc9789Cb5BF8A5bb83BFF55FD5a6) | cfAUSDe. |
| `CONFIDENTIAL_FCUSDT` | `confidential_wrapper` | [`0xA28A369Df348ac232E4DAF7B0Ef90280d8707D7F`](https://eth.blockscout.com/address/0xA28A369Df348ac232E4DAF7B0Ef90280d8707D7F) | cfcUSDT. |
| `CONFIDENTIAL_NOPAL` | `confidential_wrapper` | [`0xBf8E1DBD6564dccCCB81A23438a92794E129ECFf`](https://eth.blockscout.com/address/0xBf8E1DBD6564dccCCB81A23438a92794E129ECFf) | cnOPAL. |
| `CONFIDENTIAL_NVHOME` | `confidential_wrapper` | [`0xFcAbd11434e98cEDB57e4B3416189f600A509E2E`](https://eth.blockscout.com/address/0xFcAbd11434e98cEDB57e4B3416189f600A509E2E) | cnvHOME. |
| `CONFIDENTIAL_PAPY` | `confidential_wrapper` | [`0x9ABb8f3dC2863B1F108DeD7ea41902fEF6732A8c`](https://eth.blockscout.com/address/0x9ABb8f3dC2863B1F108DeD7ea41902fEF6732A8c) | cPAPY. |
| `CONFIDENTIAL_PENDLE` | `confidential_wrapper` | [`0x8900123F7e17709C1D80eda1E611A9503Cf1B3df`](https://eth.blockscout.com/address/0x8900123F7e17709C1D80eda1E611A9503Cf1B3df) | cPENDLE. |
| `CONFIDENTIAL_PENDLEUSDC` | `confidential_wrapper` | [`0xb6e5299fc56053DD5440104Fd6Fd2A3CD064edbC`](https://eth.blockscout.com/address/0xb6e5299fc56053DD5440104Fd6Fd2A3CD064edbC) | cpendleUSDC. |
| `CONFIDENTIAL_PPLUS` | `confidential_wrapper` | [`0xa7B2F4C31e71E4cD95e457EcbBaF4F7710AE3D2C`](https://eth.blockscout.com/address/0xa7B2F4C31e71E4cD95e457EcbBaF4F7710AE3D2C) | cPPLUS. |
| `CONFIDENTIAL_RE7COUSDC` | `confidential_wrapper` | [`0xeFA9c986810E848aB3284dE7D19884E3096CC0E0`](https://eth.blockscout.com/address/0xeFA9c986810E848aB3284dE7D19884E3096CC0E0) | cre7coUSDC. |
| `CONFIDENTIAL_ROXCUSDC` | `confidential_wrapper` | [`0xB1B18Ad1F16D744c470cb6B09Cb826AfFcc9EB30`](https://eth.blockscout.com/address/0xB1B18Ad1F16D744c470cb6B09Cb826AfFcc9EB30) | croxcUSDC. |
| `CONFIDENTIAL_ROXUSDCY` | `confidential_wrapper` | [`0x4FCCF8046FB7FB7AB76321BD39C27453e396B88f`](https://eth.blockscout.com/address/0x4FCCF8046FB7FB7AB76321BD39C27453e396B88f) | croxUSDCy. |
| `CONFIDENTIAL_SATCUSDC` | `confidential_wrapper` | [`0x724E28b71C689B005fC245E047487a892c68bDB2`](https://eth.blockscout.com/address/0x724E28b71C689B005fC245E047487a892c68bDB2) | csatcUSDC. |
| `CONFIDENTIAL_STEAKCUSDC` | `confidential_wrapper` | [`0x66Bf74E96900D1a19c7070D939D124f2F565C458`](https://eth.blockscout.com/address/0x66Bf74E96900D1a19c7070D939D124f2F565C458) | csteakcUSDC. |
| `CONFIDENTIAL_STEAKUSDT` | `confidential_wrapper` | [`0x1F6A937119c0c34Db0a2c4F000386a3BfD4A9e73`](https://eth.blockscout.com/address/0x1F6A937119c0c34Db0a2c4F000386a3BfD4A9e73) | csteakUSDT. |
| `CONFIDENTIAL_TGBP` | `confidential_wrapper` | [`0xa873750ccBafD5ec7Dd13bfD5237d7129832eDD9`](https://eth.blockscout.com/address/0xa873750ccBafD5ec7Dd13bfD5237d7129832eDD9) | ctGBP. |
| `CONFIDENTIAL_USDC` | `confidential_wrapper` | [`0xe978F22157048E5DB8E5d07971376e86671672B2`](https://eth.blockscout.com/address/0xe978F22157048E5DB8E5d07971376e86671672B2) | cUSDC. |
| `CONFIDENTIAL_USDT` | `confidential_wrapper` | [`0xAe0207C757Aa2B4019Ad96edD0092ddc63EF0c50`](https://eth.blockscout.com/address/0xAe0207C757Aa2B4019Ad96edD0092ddc63EF0c50) | cUSDT. |
| `CONFIDENTIAL_WBTC` | `confidential_wrapper` | [`0xd86aE89C089B380f064Fe01899B4071F1eb6Bb3d`](https://eth.blockscout.com/address/0xd86aE89C089B380f064Fe01899B4071F1eb6Bb3d) | cWBTC. |
| `CONFIDENTIAL_WETH` | `confidential_wrapper` | [`0xda9396b82634Ea99243cE51258B6A5Ae512D4893`](https://eth.blockscout.com/address/0xda9396b82634Ea99243cE51258B6A5Ae512D4893) | cWETH. |
| `CONFIDENTIAL_XAUT` | `confidential_wrapper` | [`0x73cc9aF9d6BEFdb3c3fAf8a5E8c05Cb95FdaEEf1`](https://eth.blockscout.com/address/0x73cc9aF9d6BEFdb3c3fAf8a5E8c05Cb95FdaEEf1) | cXAUt. |
| `CONFIDENTIAL_YZPRVT` | `confidential_wrapper` | [`0x4Ee9f7127989cACE1929217190C098b7499e8d4E`](https://eth.blockscout.com/address/0x4Ee9f7127989cACE1929217190C098b7499e8d4E) | cyzPRVT. |
| `CONFIDENTIAL_ZAMA` | `confidential_wrapper` | [`0x80CB147Fd86dC6dEe3Eee7e4Cee33d1397d98071`](https://eth.blockscout.com/address/0x80CB147Fd86dC6dEe3Eee7e4Cee33d1397d98071) | cZAMA. |
| `HANDLE_ALLOWER` | `handle_allower` | [`0x523c3041afCF80cB13AA78302DB2d562C1B3eC3F`](https://eth.blockscout.com/address/0x523c3041afCF80cB13AA78302DB2d562C1B3eC3F) | HandleAllower. Turns an encrypted input into a handle other addresses can use, for multisig transfers. |

### Confidential DeFi

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `BITWISE_AUSD_PREMIUM_RWA_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0xe396FD82a7Aa2F89C16505c1AD46e91F3bc7d3b0`](https://eth.blockscout.com/address/0xe396FD82a7Aa2F89C16505c1AD46e91F3bc7d3b0) | DepositVaultBatcherConfidential. Batches confidential assets into the Bitwise Premium RWA AUSD vault. Deploy block 25976034. |
| `BITWISE_AUSD_PREMIUM_RWA_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0x52FfC3Aa2372D42d1cB413C0E36659ffF1e58EC1`](https://eth.blockscout.com/address/0x52FfC3Aa2372D42d1cB413C0E36659ffF1e58EC1) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Bitwise Premium RWA AUSD vault. |
| `BITWISE_AUSD_PREMIUM_RWA_VAULT` | `vault` | [`0xB344e331A3cDa61D329fb3Cca2Be5942da87c418`](https://eth.blockscout.com/address/0xB344e331A3cDa61D329fb3Cca2Be5942da87c418) | PAPY. Morpho VaultV2 'Bitwise Premium RWA AUSD'. Its share token is the underlying of CONFIDENTIAL_PAPY. |
| `CONFIDENTIAL_WINTERMUTE_WBTC_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0xAC82e75FBA31122c1FEb575ebc371aA2EF78604D`](https://eth.blockscout.com/address/0xAC82e75FBA31122c1FEb575ebc371aA2EF78604D) | DepositVaultBatcherConfidential. Batches confidential assets into the Wintermute Confidential WBTC vault. Deploy block 25976163. |
| `CONFIDENTIAL_WINTERMUTE_WBTC_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0x83540Af3adFc4d3133139D57D4BAB17828902F05`](https://eth.blockscout.com/address/0x83540Af3adFc4d3133139D57D4BAB17828902F05) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Wintermute Confidential WBTC vault. |
| `CONFIDENTIAL_WINTERMUTE_WBTC_VAULT` | `vault` | [`0x3d5EcCb62974178236A768A7ef14D3ce468Fbe91`](https://eth.blockscout.com/address/0x3d5EcCb62974178236A768A7ef14D3ce468Fbe91) | armcWBTC. Morpho VaultV2 'Wintermute Confidential WBTC'. Its share token is the underlying of CONFIDENTIAL_ARMCWBTC. |
| `CONFIDENTIAL_WINTERMUTE_WBTC_WHITELIST_SEND_ASSETS_GATE` | `whitelist_gate` | [`0x1460784324F78c293F6F4668a9ba047A5925e264`](https://eth.blockscout.com/address/0x1460784324F78c293F6F4668a9ba047A5925e264) | WhitelistSendAssetsGate on the Wintermute Confidential WBTC vault; allowlists its deposit batcher as the vault's depositor. |
| `FLOWDESK_AUSD_RWA_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0xae09d50C6B6E91D9FBE50D168eA6567759e930f8`](https://eth.blockscout.com/address/0xae09d50C6B6E91D9FBE50D168eA6567759e930f8) | DepositVaultBatcherConfidential. Batches confidential assets into the Flowdesk AUSD RWA Strategy vault. Deploy block 25976042. |
| `FLOWDESK_AUSD_RWA_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0xE7761e3864b077728cafE4E18e9c8C23B6F896D0`](https://eth.blockscout.com/address/0xE7761e3864b077728cafE4E18e9c8C23B6F896D0) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Flowdesk AUSD RWA Strategy vault. |
| `FLOWDESK_AUSD_RWA_VAULT` | `vault` | [`0x32401B9fb79065Bc15949DE0BD43927492f02F0C`](https://eth.blockscout.com/address/0x32401B9fb79065Bc15949DE0BD43927492f02F0C) | fAUSDe. Morpho VaultV2 'Flowdesk AUSD RWA Strategy'. Its share token is the underlying of CONFIDENTIAL_FAUSDE. |
| `FLOWDESK_USDT_HIGH_YIELD_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0xbEbee65445dAD2F31628ADd14535fd0B3fC915b4`](https://eth.blockscout.com/address/0xbEbee65445dAD2F31628ADd14535fd0B3fC915b4) | DepositVaultBatcherConfidential. Batches confidential assets into the Flowdesk Confidential High Yield USDT vault. Deploy block 25976050. |
| `FLOWDESK_USDT_HIGH_YIELD_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0xd2f3f554F995c12e2BfE5E155397cB6272643744`](https://eth.blockscout.com/address/0xd2f3f554F995c12e2BfE5E155397cB6272643744) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Flowdesk Confidential High Yield USDT vault. |
| `FLOWDESK_USDT_HIGH_YIELD_VAULT` | `vault` | [`0xb48C056C5608bA2Ee4cD94AF2bF4b1F25295Bd7e`](https://eth.blockscout.com/address/0xb48C056C5608bA2Ee4cD94AF2bF4b1F25295Bd7e) | fcUSDT. Morpho VaultV2 'Flowdesk Confidential High Yield USDT'. Its share token is the underlying of CONFIDENTIAL_FCUSDT. |
| `FLOWDESK_USDT_HIGH_YIELD_WHITELIST_SEND_ASSETS_GATE` | `whitelist_gate` | [`0x2bBBa2FD0ae8976c798499477c03b47B88FBa9fA`](https://eth.blockscout.com/address/0x2bBBa2FD0ae8976c798499477c03b47B88FBa9fA) | WhitelistSendAssetsGate on the Flowdesk Confidential High Yield USDT vault; allowlists its deposit batcher as the vault's depositor. |
| `NUVA_HOME_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0x5e17f16E4809Cff7b9EF5F675E5310f9231d8EEb`](https://eth.blockscout.com/address/0x5e17f16E4809Cff7b9EF5F675E5310f9231d8EEb) | Deposit vault batcher (nuva-home). Batches confidential assets into the nuva-home vault. Deploy block 26407048. |
| `NUVA_HOME_REDEEM_VAULT_BATCHER_1` | `vault_batcher` | [`0xF9Dbd6E545e727B1116c6846B1c720356b851fe6`](https://eth.blockscout.com/address/0xF9Dbd6E545e727B1116c6846B1c720356b851fe6) | Redeem vault batcher (nuva-home). Batches confidential share redemptions from the nuva-home vault. Rotation 1 of 6. |
| `NUVA_HOME_REDEEM_VAULT_BATCHER_2` | `vault_batcher` | [`0x64a9dC239E9CE46dCA1da491279a6a0C29339460`](https://eth.blockscout.com/address/0x64a9dC239E9CE46dCA1da491279a6a0C29339460) | Redeem vault batcher (nuva-home). Batches confidential share redemptions from the nuva-home vault. Rotation 2 of 6. |
| `NUVA_HOME_REDEEM_VAULT_BATCHER_3` | `vault_batcher` | [`0xAD75E4e9BCCFCDc93927D293E927B6D50c260EE2`](https://eth.blockscout.com/address/0xAD75E4e9BCCFCDc93927D293E927B6D50c260EE2) | Redeem vault batcher (nuva-home). Batches confidential share redemptions from the nuva-home vault. Rotation 3 of 6. |
| `NUVA_HOME_REDEEM_VAULT_BATCHER_4` | `vault_batcher` | [`0x8dFE239a7a4e0A5315786c3dF92CB0a1aB1D0858`](https://eth.blockscout.com/address/0x8dFE239a7a4e0A5315786c3dF92CB0a1aB1D0858) | Redeem vault batcher (nuva-home). Batches confidential share redemptions from the nuva-home vault. Rotation 4 of 6. |
| `NUVA_HOME_REDEEM_VAULT_BATCHER_5` | `vault_batcher` | [`0xD551180EA53DA0bE7647B5b57fF011E16534c071`](https://eth.blockscout.com/address/0xD551180EA53DA0bE7647B5b57fF011E16534c071) | Redeem vault batcher (nuva-home). Batches confidential share redemptions from the nuva-home vault. Rotation 5 of 6. |
| `NUVA_HOME_REDEEM_VAULT_BATCHER_6` | `vault_batcher` | [`0xd274f32c9133B794ffE1849f1a9B8d0Ad58Ea04f`](https://eth.blockscout.com/address/0xd274f32c9133B794ffE1849f1a9B8d0Ad58Ea04f) | Redeem vault batcher (nuva-home). Batches confidential share redemptions from the nuva-home vault. Rotation 6 of 6. |
| `NUVA_HOME_V2_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0x306e37D42606A729d2DeF5A2b1b9405F590AFb83`](https://eth.blockscout.com/address/0x306e37D42606A729d2DeF5A2b1b9405F590AFb83) | Deposit vault batcher (nuva-home). Batches confidential assets into the nuva-home-v2 vault. Deploy block 26693501. |
| `NUVA_HOME_V2_REDEEM_VAULT_BATCHER_1` | `vault_batcher` | [`0xb8A8a201ca98e2018c506bFeA1A6d7a33845367A`](https://eth.blockscout.com/address/0xb8A8a201ca98e2018c506bFeA1A6d7a33845367A) | Redeem vault batcher (nuva-home). Batches confidential share redemptions from the nuva-home-v2 vault. Rotation 1 of 6. |
| `NUVA_HOME_V2_REDEEM_VAULT_BATCHER_2` | `vault_batcher` | [`0x0331Bf0172D6cEe24f409F3889382cF43F745b11`](https://eth.blockscout.com/address/0x0331Bf0172D6cEe24f409F3889382cF43F745b11) | Redeem vault batcher (nuva-home). Batches confidential share redemptions from the nuva-home-v2 vault. Rotation 2 of 6. |
| `NUVA_HOME_V2_REDEEM_VAULT_BATCHER_3` | `vault_batcher` | [`0x8899AE828C348624D17216fF670EE4C55FA0D370`](https://eth.blockscout.com/address/0x8899AE828C348624D17216fF670EE4C55FA0D370) | Redeem vault batcher (nuva-home). Batches confidential share redemptions from the nuva-home-v2 vault. Rotation 3 of 6. |
| `NUVA_HOME_V2_REDEEM_VAULT_BATCHER_4` | `vault_batcher` | [`0xC7da56E48A560288fD90b7f33BC325a638993AAF`](https://eth.blockscout.com/address/0xC7da56E48A560288fD90b7f33BC325a638993AAF) | Redeem vault batcher (nuva-home). Batches confidential share redemptions from the nuva-home-v2 vault. Rotation 4 of 6. |
| `NUVA_HOME_V2_REDEEM_VAULT_BATCHER_5` | `vault_batcher` | [`0x9027160fdA012aE212e7e103DBDD4b2d8b96aB3C`](https://eth.blockscout.com/address/0x9027160fdA012aE212e7e103DBDD4b2d8b96aB3C) | Redeem vault batcher (nuva-home). Batches confidential share redemptions from the nuva-home-v2 vault. Rotation 5 of 6. |
| `NUVA_HOME_V2_REDEEM_VAULT_BATCHER_6` | `vault_batcher` | [`0x7BaC1269e47b54Fc2ED95eCD25861479E998A80f`](https://eth.blockscout.com/address/0x7BaC1269e47b54Fc2ED95eCD25861479E998A80f) | Redeem vault batcher (nuva-home). Batches confidential share redemptions from the nuva-home-v2 vault. Rotation 6 of 6. |
| `NUVA_HOME_VAULT` | `vault` | [`0x5415a15Fa701B857E51F609B4449f7E0e9e708dB`](https://eth.blockscout.com/address/0x5415a15Fa701B857E51F609B4449f7E0e9e708dB) | Vault of the nuva-home confidential vault: the vault batchers deposit into it and redeem from it. |
| `PLUME_OPAL_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0xe498783A298b4F24b6Fc5779F0BAF3E89D83C941`](https://eth.blockscout.com/address/0xe498783A298b4F24b6Fc5779F0BAF3E89D83C941) | Deposit vault batcher (nest). Batches confidential assets into the plume-opal vault. Deploy block 26441629. |
| `PLUME_OPAL_REDEEM_VAULT_BATCHER_1` | `vault_batcher` | [`0x75554e2aa9892a506fbb1FcFc61E65Fd609e19Da`](https://eth.blockscout.com/address/0x75554e2aa9892a506fbb1FcFc61E65Fd609e19Da) | Redeem vault batcher (nest). Batches confidential share redemptions from the plume-opal vault. Rotation 1 of 2. |
| `PLUME_OPAL_REDEEM_VAULT_BATCHER_2` | `vault_batcher` | [`0x24EDE95bEBfFbea9C44240a01Ce0552E9388f990`](https://eth.blockscout.com/address/0x24EDE95bEBfFbea9C44240a01Ce0552E9388f990) | Redeem vault batcher (nest). Batches confidential share redemptions from the plume-opal vault. Rotation 2 of 2. |
| `PLUME_OPAL_VAULT` | `vault` | [`0xD258029cF5a177e3306E09Fbea63424543a505c0`](https://eth.blockscout.com/address/0xD258029cF5a177e3306E09Fbea63424543a505c0) | nOPAL. Vault of the plume-opal confidential vault: the vault batchers deposit into it and redeem from it. |
| `RE7_ONDO_USDC_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0xc6C2682Bb5424b0e717d59D13cAd6A24eD183595`](https://eth.blockscout.com/address/0xc6C2682Bb5424b0e717d59D13cAd6A24eD183595) | Deposit vault batcher (erc4626). Batches confidential assets into the re7-ondo-usdc vault. Deploy block 26407074. |
| `RE7_ONDO_USDC_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0xC00dfeB2aC86128282947336FE81c4a924C6B522`](https://eth.blockscout.com/address/0xC00dfeB2aC86128282947336FE81c4a924C6B522) | Redeem vault batcher (erc4626). Batches confidential share redemptions from the re7-ondo-usdc vault. |
| `RE7_ONDO_USDC_VAULT` | `vault` | [`0x181E5738D593CE29CcDC91bC562D45da3c480796`](https://eth.blockscout.com/address/0x181E5738D593CE29CcDC91bC562D45da3c480796) | re7coUSDC. Vault of the re7-ondo-usdc confidential vault: the vault batchers deposit into it and redeem from it. |
| `RE7_ONDO_USDC_WHITELIST_SEND_ASSETS_GATE` | `whitelist_gate` | [`0x41D105e98Ac63F19915d26Adb1160866f7A40D93`](https://eth.blockscout.com/address/0x41D105e98Ac63F19915d26Adb1160866f7A40D93) | WhitelistSendAssetsGate on the re7-ondo-usdc vault: only listed addresses send it assets. |
| `REWARD_AIRDROP_FACTORY` | `reward_airdrop_factory` | [`0x3c6a7Ae9f03a7c2c30938bae94a75491027d470C`](https://eth.blockscout.com/address/0x3c6a7Ae9f03a7c2c30938bae94a75491027d470C) | Reward airdrop factory. Creates the confidential Merkl reward airdrops. |
| `ROCKAWAYX_USDC_HIGH_YIELD_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0x2dEAFB36F3B118d434CDE4708e8350eae918724d`](https://eth.blockscout.com/address/0x2dEAFB36F3B118d434CDE4708e8350eae918724d) | DepositVaultBatcherConfidential. Batches confidential assets into the RockawayX USDC Yield vault. Deploy block 25976058. |
| `ROCKAWAYX_USDC_HIGH_YIELD_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0xf18Ad9F94a7EA994FdCbC5fD5C5Da326a341d8a8`](https://eth.blockscout.com/address/0xf18Ad9F94a7EA994FdCbC5fD5C5Da326a341d8a8) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the RockawayX USDC Yield vault. |
| `ROCKAWAYX_USDC_HIGH_YIELD_VAULT` | `vault` | [`0xE0181090c22579B6A217f1522cbf8c9f1F0C1965`](https://eth.blockscout.com/address/0xE0181090c22579B6A217f1522cbf8c9f1F0C1965) | roxUSDCy. Morpho VaultV2 'RockawayX USDC Yield'. Its share token is the underlying of CONFIDENTIAL_ROXUSDCY. |
| `ROCKAWAYX_USDC_RWA_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0x084fd3a517D6DaE1f8E3E5481b65107fd7e5eEc1`](https://eth.blockscout.com/address/0x084fd3a517D6DaE1f8E3E5481b65107fd7e5eEc1) | DepositVaultBatcherConfidential. Batches confidential assets into the RockawayX Confidential RWA USDC vault. Deploy block 25976066. |
| `ROCKAWAYX_USDC_RWA_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0x43e8f7B280B19637d2A7e3008657282AaF2C0E4b`](https://eth.blockscout.com/address/0x43e8f7B280B19637d2A7e3008657282AaF2C0E4b) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the RockawayX Confidential RWA USDC vault. |
| `ROCKAWAYX_USDC_RWA_VAULT` | `vault` | [`0xc207d3f66537D7F66456808379A0E560cF20Da36`](https://eth.blockscout.com/address/0xc207d3f66537D7F66456808379A0E560cF20Da36) | roxcUSDC. Morpho VaultV2 'RockawayX Confidential RWA USDC'. Its share token is the underlying of CONFIDENTIAL_ROXCUSDC. |
| `ROCKAWAYX_USDC_RWA_WHITELIST_SEND_ASSETS_GATE` | `whitelist_gate` | [`0x51f667A68C2EbeC5018019d7D75Fd5c0eD70D525`](https://eth.blockscout.com/address/0x51f667A68C2EbeC5018019d7D75Fd5c0eD70D525) | WhitelistSendAssetsGate on the RockawayX Confidential RWA USDC vault; allowlists its deposit batcher as the vault's depositor. |
| `SATURN_USDC_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0x2Eb076e4E5b50e567Bc10cBFEb7A319268437b14`](https://eth.blockscout.com/address/0x2Eb076e4E5b50e567Bc10cBFEb7A319268437b14) | Deposit vault batcher (erc4626). Batches confidential assets into the saturn-usdc vault. Deploy block 26407089. |
| `SATURN_USDC_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0x6E9820dE87a378D4062C88E181Cf3CF3146Cb17b`](https://eth.blockscout.com/address/0x6E9820dE87a378D4062C88E181Cf3CF3146Cb17b) | Redeem vault batcher (erc4626). Batches confidential share redemptions from the saturn-usdc vault. |
| `SATURN_USDC_VAULT` | `vault` | [`0x7F876BF31089A8D13ccF8F1158Ef7bFecA2dDF94`](https://eth.blockscout.com/address/0x7F876BF31089A8D13ccF8F1158Ef7bFecA2dDF94) | satcUSDC. Vault of the saturn-usdc confidential vault: the vault batchers deposit into it and redeem from it. |
| `SATURN_USDC_WHITELIST_SEND_ASSETS_GATE` | `whitelist_gate` | [`0x6C20e82999854BCa3057f8f6B4f4D3514fB7CD6C`](https://eth.blockscout.com/address/0x6C20e82999854BCa3057f8f6B4f4D3514fB7CD6C) | WhitelistSendAssetsGate on the saturn-usdc vault: only listed addresses send it assets. |
| `STEAKHOUSE_CONFIDENTIAL_PRIME_USDC_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0xA07c00A3b955B805B3Ea76b086f95a3e793715D5`](https://eth.blockscout.com/address/0xA07c00A3b955B805B3Ea76b086f95a3e793715D5) | DepositVaultBatcherConfidential. Batches confidential assets into the Steakhouse Confidential Prime USDC vault. Generation 3 (current). Deploy block 25977975. |
| `STEAKHOUSE_CONFIDENTIAL_PRIME_USDC_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0x3a906d6509EB4171Ee9fC71D083fb1638BaF083D`](https://eth.blockscout.com/address/0x3a906d6509EB4171Ee9fC71D083fb1638BaF083D) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Steakhouse Confidential Prime USDC vault. Generation 3 (current). |
| `STEAKHOUSE_CONFIDENTIAL_PRIME_USDC_VAULT` | `vault` | [`0xbEEF00A59B577423653A1526c7009bdE103F542B`](https://eth.blockscout.com/address/0xbEEF00A59B577423653A1526c7009bdE103F542B) | steakcUSDC. Third-party Morpho VaultV2 'Steakhouse Confidential Prime USDC'. Yield source of the confidential vault; its share token is the underlying of CONFIDENTIAL_STEAKCUSDC. |
| `STEAKHOUSE_CONFIDENTIAL_PRIME_USDC_WHITELIST_SEND_ASSETS_GATE` | `whitelist_gate` | [`0x47C591A3BC346913d0b6bDD96FB50E34efA268Aa`](https://eth.blockscout.com/address/0x47C591A3BC346913d0b6bDD96FB50E34efA268Aa) | WhitelistSendAssetsGate on the Steakhouse USDC vault; allowlists DEPOSIT_VAULT_BATCHER as the vault's only depositor. |
| `STEAKHOUSE_TGBP_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0xfD899e481C7349d107005feFb1d19F33923b481A`](https://eth.blockscout.com/address/0xfD899e481C7349d107005feFb1d19F33923b481A) | DepositVaultBatcherConfidential. Batches confidential assets into the Steakhouse tGBP vault. Deploy block 25976075. |
| `STEAKHOUSE_TGBP_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0x2FB51a8fe20D9cc830b9CA5251f8d845eb5BAAa7`](https://eth.blockscout.com/address/0x2FB51a8fe20D9cc830b9CA5251f8d845eb5BAAa7) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Steakhouse tGBP vault. |
| `STEAKHOUSE_TGBP_VAULT` | `vault` | [`0xbeeffABcd0dB09589Dd21854aa760C52aB4bf04F`](https://eth.blockscout.com/address/0xbeeffABcd0dB09589Dd21854aa760C52aB4bf04F) | bbqTGBP. Morpho VaultV2 'Steakhouse tGBP'. Its share token is the underlying of CONFIDENTIAL_BBQTGBP. |
| `STEAKHOUSE_USDC_HIGH_YIELD_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0x321C9AaB1390100f6e7fE1735a928ec0F16252f0`](https://eth.blockscout.com/address/0x321C9AaB1390100f6e7fE1735a928ec0F16252f0) | DepositVaultBatcherConfidential. Batches confidential assets into the Steakhouse High Yield USDC vault. Deploy block 25976085. |
| `STEAKHOUSE_USDC_HIGH_YIELD_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0x807C367dA7B9228643b06390e199E33ccA7Cc533`](https://eth.blockscout.com/address/0x807C367dA7B9228643b06390e199E33ccA7Cc533) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Steakhouse High Yield USDC vault. |
| `STEAKHOUSE_USDC_HIGH_YIELD_VAULT` | `vault` | [`0xbeeff2C5bF38f90e3482a8b19F12E5a6D2FCa757`](https://eth.blockscout.com/address/0xbeeff2C5bF38f90e3482a8b19F12E5a6D2FCa757) | bbqUSDC. Morpho VaultV2 'Steakhouse High Yield USDC'. Its share token is the underlying of CONFIDENTIAL_BBQUSDC. |
| `STEAKHOUSE_USDT_HIGH_YIELD_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0xe1Bc291CF6fD71173dB73D58f1b25fC371B9Aa6D`](https://eth.blockscout.com/address/0xe1Bc291CF6fD71173dB73D58f1b25fC371B9Aa6D) | DepositVaultBatcherConfidential. Batches confidential assets into the Steakhouse High Yield USDT vault. Deploy block 25976097. |
| `STEAKHOUSE_USDT_HIGH_YIELD_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0xFc659Fa98AC62970cAe2C594Be32fe4F8b844Ea3`](https://eth.blockscout.com/address/0xFc659Fa98AC62970cAe2C594Be32fe4F8b844Ea3) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Steakhouse High Yield USDT vault. |
| `STEAKHOUSE_USDT_HIGH_YIELD_VAULT` | `vault` | [`0xbeeff07d991C04CD640DE9F15C08ba59c4FEDEb7`](https://eth.blockscout.com/address/0xbeeff07d991C04CD640DE9F15C08ba59c4FEDEb7) | bbqUSDT. Morpho VaultV2 'Steakhouse High Yield USDT'. Its share token is the underlying of CONFIDENTIAL_BBQUSDT. |
| `STEAKHOUSE_USDT_PRIME_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0x737F4558c0cC7C29b56dd13c34B68e967C91E399`](https://eth.blockscout.com/address/0x737F4558c0cC7C29b56dd13c34B68e967C91E399) | DepositVaultBatcherConfidential. Batches confidential assets into the Steakhouse Prime USDT vault. Deploy block 25976104. |
| `STEAKHOUSE_USDT_PRIME_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0x7Afb2CD6D41C379e3d8B46f206346b63A67F4d43`](https://eth.blockscout.com/address/0x7Afb2CD6D41C379e3d8B46f206346b63A67F4d43) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Steakhouse Prime USDT vault. |
| `STEAKHOUSE_USDT_PRIME_VAULT` | `vault` | [`0xbeef003C68896c7D2c3c60d363e8d71a49Ab2bf9`](https://eth.blockscout.com/address/0xbeef003C68896c7D2c3c60d363e8d71a49Ab2bf9) | steakUSDT. Morpho VaultV2 'Steakhouse Prime USDT'. Its share token is the underlying of CONFIDENTIAL_STEAKUSDT. |
| `VAULT_BATCHER_ROUTER` | `vault_batcher_router` | [`0x11c6Acfd368DDFAB97d15649eB8043C0197fac4C`](https://eth.blockscout.com/address/0x11c6Acfd368DDFAB97d15649eB8043C0197fac4C) | VaultBatcherConfidentialRouter. Ownerless; fans one confidential deposit or redemption out across several vault batchers. Accepts only wrappers listed on TOKEN_WRAPPER_REGISTRY. |
| `WINTERMUTE_USDC_PENDLE_LOOPING_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0x1B731EC615165094Ec4d695b0a1c8eE31366Cf84`](https://eth.blockscout.com/address/0x1B731EC615165094Ec4d695b0a1c8eE31366Cf84) | DepositVaultBatcherConfidential. Batches confidential assets into the Pendle Ecosystem USDC vault. Deploy block 25976114. |
| `WINTERMUTE_USDC_PENDLE_LOOPING_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0xD671b562fdecE574da12295D1680F6a7a0af2963`](https://eth.blockscout.com/address/0xD671b562fdecE574da12295D1680F6a7a0af2963) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Pendle Ecosystem USDC vault. |
| `WINTERMUTE_USDC_PENDLE_LOOPING_VAULT` | `vault` | [`0x55C1B6e461a6334B567bAF0FEb5D728715446f05`](https://eth.blockscout.com/address/0x55C1B6e461a6334B567bAF0FEb5D728715446f05) | pendleUSDC. Morpho VaultV2 'Pendle Ecosystem USDC'. Its share token is the underlying of CONFIDENTIAL_PENDLEUSDC. |
| `WINTERMUTE_USDC_PRIME_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0xd26F1546e7aFD5881F132967637957416802865A`](https://eth.blockscout.com/address/0xd26F1546e7aFD5881F132967637957416802865A) | DepositVaultBatcherConfidential. Batches confidential assets into the Wintermute USDC Prime vault. Deploy block 25976124. |
| `WINTERMUTE_USDC_PRIME_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0x2B5eB25dA24dcd00A825487c60401F9736091006`](https://eth.blockscout.com/address/0x2B5eB25dA24dcd00A825487c60401F9736091006) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Wintermute USDC Prime vault. |
| `WINTERMUTE_USDC_PRIME_VAULT` | `vault` | [`0x5dc53a23AdC9f2Bed98de6F59F7F309a7c71FF2B`](https://eth.blockscout.com/address/0x5dc53a23AdC9f2Bed98de6F59F7F309a7c71FF2B) | armUSDCp. Morpho VaultV2 'Wintermute USDC Prime'. Its share token is the underlying of CONFIDENTIAL_ARMUSDCP. |
| `WINTERMUTE_USDC_SELECT_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0x87356ade88315aed3aC61B42caCC3a263730B1BD`](https://eth.blockscout.com/address/0x87356ade88315aed3aC61B42caCC3a263730B1BD) | DepositVaultBatcherConfidential. Batches confidential assets into the Wintermute USDC Select vault. Deploy block 25976134. |
| `WINTERMUTE_USDC_SELECT_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0x4f555b54842E609bA62843E0Ab4Ff184A436772e`](https://eth.blockscout.com/address/0x4f555b54842E609bA62843E0Ab4Ff184A436772e) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Wintermute USDC Select vault. |
| `WINTERMUTE_USDC_SELECT_VAULT` | `vault` | [`0xA2EAaD0D586cF9FD73bb2c09cF6A7E3e187D68cd`](https://eth.blockscout.com/address/0xA2EAaD0D586cF9FD73bb2c09cF6A7E3e187D68cd) | armUSDCs. Morpho VaultV2 'Wintermute USDC Select'. Its share token is the underlying of CONFIDENTIAL_ARMUSDCS. |
| `WINTERMUTE_USDT_PRIME_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0xFb21951F291E742f24aB4F5c0c11e7BC8864142A`](https://eth.blockscout.com/address/0xFb21951F291E742f24aB4F5c0c11e7BC8864142A) | DepositVaultBatcherConfidential. Batches confidential assets into the Wintermute USDT Prime vault. Deploy block 25976144. |
| `WINTERMUTE_USDT_PRIME_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0x99384d982399a9D890873E402EC04DEE7dad8737`](https://eth.blockscout.com/address/0x99384d982399a9D890873E402EC04DEE7dad8737) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Wintermute USDT Prime vault. |
| `WINTERMUTE_USDT_PRIME_VAULT` | `vault` | [`0xBf29043164660C60A2a72Cd15FFe2304e87B6838`](https://eth.blockscout.com/address/0xBf29043164660C60A2a72Cd15FFe2304e87B6838) | armUSDTp. Morpho VaultV2 'Wintermute USDT Prime'. Its share token is the underlying of CONFIDENTIAL_ARMUSDTP. |
| `WINTERMUTE_USDT_SELECT_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0x7320830992a924e6D2f3D3E9A74fbd103E9A20AE`](https://eth.blockscout.com/address/0x7320830992a924e6D2f3D3E9A74fbd103E9A20AE) | DepositVaultBatcherConfidential. Batches confidential assets into the Wintermute USDT Select vault. Deploy block 25976153. |
| `WINTERMUTE_USDT_SELECT_REDEEM_VAULT_BATCHER` | `vault_batcher` | [`0x79e621c35B93329bbB6F06D9635981B9a5f4a255`](https://eth.blockscout.com/address/0x79e621c35B93329bbB6F06D9635981B9a5f4a255) | RedeemVaultBatcherConfidential. Batches confidential share redemptions from the Wintermute USDT Select vault. |
| `WINTERMUTE_USDT_SELECT_VAULT` | `vault` | [`0x500aE64100D7DbDb640531085C2F5d40cDC8930D`](https://eth.blockscout.com/address/0x500aE64100D7DbDb640531085C2F5d40cDC8930D) | armUSDTs. Morpho VaultV2 'Wintermute USDT Select'. Its share token is the underlying of CONFIDENTIAL_ARMUSDTS. |
| `YUZU_YZPRVT_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0x480218D6DcAf949EBe2C1c00298F1F4fF825Dd17`](https://eth.blockscout.com/address/0x480218D6DcAf949EBe2C1c00298F1F4fF825Dd17) | Deposit vault batcher (yuzu). Batches confidential assets into the yuzu-yzprvt vault. Deploy block 26407102. |
| `YUZU_YZPRVT_REDEEM_VAULT_BATCHER_1` | `vault_batcher` | [`0x245B57e81222c3B49f7c7c2546275b31aEB34228`](https://eth.blockscout.com/address/0x245B57e81222c3B49f7c7c2546275b31aEB34228) | Redeem vault batcher (yuzu). Batches confidential share redemptions from the yuzu-yzprvt vault. Rotation 1 of 4. |
| `YUZU_YZPRVT_REDEEM_VAULT_BATCHER_2` | `vault_batcher` | [`0x508874D8fA085f46434CEF344c85030893c923E3`](https://eth.blockscout.com/address/0x508874D8fA085f46434CEF344c85030893c923E3) | Redeem vault batcher (yuzu). Batches confidential share redemptions from the yuzu-yzprvt vault. Rotation 2 of 4. |
| `YUZU_YZPRVT_REDEEM_VAULT_BATCHER_3` | `vault_batcher` | [`0xe7326eC1aDBf1DcbBc89eAACEcEc1B5276C16594`](https://eth.blockscout.com/address/0xe7326eC1aDBf1DcbBc89eAACEcEc1B5276C16594) | Redeem vault batcher (yuzu). Batches confidential share redemptions from the yuzu-yzprvt vault. Rotation 3 of 4. |
| `YUZU_YZPRVT_REDEEM_VAULT_BATCHER_4` | `vault_batcher` | [`0x174d8cc703E7EA265EE1eba7b38a0b6419F5d61f`](https://eth.blockscout.com/address/0x174d8cc703E7EA265EE1eba7b38a0b6419F5d61f) | Redeem vault batcher (yuzu). Batches confidential share redemptions from the yuzu-yzprvt vault. Rotation 4 of 4. |
| `YUZU_YZPRVT_V2_DEPOSIT_VAULT_BATCHER` | `vault_batcher` | [`0x3060252214A1D0aBf5000B0D9182E7D684336bC0`](https://eth.blockscout.com/address/0x3060252214A1D0aBf5000B0D9182E7D684336bC0) | Deposit vault batcher (yuzu). Batches confidential assets into the yuzu-yzprvt-v2 vault. Deploy block 26693517. |
| `YUZU_YZPRVT_V2_REDEEM_VAULT_BATCHER_1` | `vault_batcher` | [`0x27037D08fCb9D36cFd290721dC111eDDEfe6Fc97`](https://eth.blockscout.com/address/0x27037D08fCb9D36cFd290721dC111eDDEfe6Fc97) | Redeem vault batcher (yuzu). Batches confidential share redemptions from the yuzu-yzprvt-v2 vault. Rotation 1 of 4. |
| `YUZU_YZPRVT_V2_REDEEM_VAULT_BATCHER_2` | `vault_batcher` | [`0x5302B322c4Be5d96695B9900E90A3cA1B0eAbA4A`](https://eth.blockscout.com/address/0x5302B322c4Be5d96695B9900E90A3cA1B0eAbA4A) | Redeem vault batcher (yuzu). Batches confidential share redemptions from the yuzu-yzprvt-v2 vault. Rotation 2 of 4. |
| `YUZU_YZPRVT_V2_REDEEM_VAULT_BATCHER_3` | `vault_batcher` | [`0x628e778a19845Dc805d32Efd4bf05D59ca4027db`](https://eth.blockscout.com/address/0x628e778a19845Dc805d32Efd4bf05D59ca4027db) | Redeem vault batcher (yuzu). Batches confidential share redemptions from the yuzu-yzprvt-v2 vault. Rotation 3 of 4. |
| `YUZU_YZPRVT_V2_REDEEM_VAULT_BATCHER_4` | `vault_batcher` | [`0x116d3B61dac5dd7CB09162D6F7a6849e1eFE6Bb2`](https://eth.blockscout.com/address/0x116d3B61dac5dd7CB09162D6F7a6849e1eFE6Bb2) | Redeem vault batcher (yuzu). Batches confidential share redemptions from the yuzu-yzprvt-v2 vault. Rotation 4 of 4. |
| `YUZU_YZPRVT_VAULT` | `vault` | [`0xC15bBF1Ad6129859628d06115a64581006EC62aC`](https://eth.blockscout.com/address/0xC15bBF1Ad6129859628d06115a64581006EC62aC) | yzPRVT. Vault of the yuzu-yzprvt confidential vault: the vault batchers deposit into it and redeem from it. |

### Confidential swap

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `CONFIDENTIAL_SWAP` | `confidential_swap` | [`0x8Fe22dC7e624c02b1805d41E09741490E1018C01`](https://eth.blockscout.com/address/0x8Fe22dC7e624c02b1805d41E09741490E1018C01) | ConfidentialSwap (UUPS proxy), the RFQ protocol for swaps between confidential tokens. |

### Staking

#### Protocol staking

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `PROTOCOL_STAKING_COPROCESSOR` | `protocol_staking` | [`0x7147485b892158f2B875f7aC5Ea48A9937C66AE8`](https://eth.blockscout.com/address/0x7147485b892158f2B875f7aC5Ea48A9937C66AE8) | — |
| `PROTOCOL_STAKING_KMS` | `protocol_staking` | [`0xe9b176CCaA8840DC3b3567bb83e2cD2a6c36F4Ab`](https://eth.blockscout.com/address/0xe9b176CCaA8840DC3b3567bb83e2cD2a6c36F4Ab) | — |

#### Operator staking

| Operator | Role | Staking | Rewarder |
| -------- | ---- | ------- | -------- |
| `artifact` | `coprocessor` | [`0xf5A0f502C98Df9dC22A4E4f251eC3c75f2aD8098`](https://eth.blockscout.com/address/0xf5A0f502C98Df9dC22A4E4f251eC3c75f2aD8098) | [`0x661305a9b15691d05B2238404949fE164eA4ca75`](https://eth.blockscout.com/address/0x661305a9b15691d05B2238404949fE164eA4ca75) |
| `blockscape` | `coprocessor` | [`0x126D6B697aD04228657Ba677c71CfE20A8745b03`](https://eth.blockscout.com/address/0x126D6B697aD04228657Ba677c71CfE20A8745b03) | [`0xAf948D2207BbaEC6737975A498F528Fc40E8EAAb`](https://eth.blockscout.com/address/0xAf948D2207BbaEC6737975A498F528Fc40E8EAAb) |
| `conduit` | `kms` | [`0x50C271E25Ee953DD21E916311db81E228c9Bdb59`](https://eth.blockscout.com/address/0x50C271E25Ee953DD21E916311db81E228c9Bdb59) | [`0x13332Ceadc4c00e50955BD84F8aA9E9f6D007849`](https://eth.blockscout.com/address/0x13332Ceadc4c00e50955BD84F8aA9E9f6D007849) |
| `dfns` | `kms` | [`0xB9689c08A634B076849E61Ea4E42AB44aE2e5e2d`](https://eth.blockscout.com/address/0xB9689c08A634B076849E61Ea4E42AB44aE2e5e2d) | [`0x4033baE29f0328B3A0CB4Ba5ea8eBAa9d1EEBBF2`](https://eth.blockscout.com/address/0x4033baE29f0328B3A0CB4Ba5ea8eBAa9d1EEBBF2) |
| `etherscan` | `kms` | [`0x93c931278A2aad1916783F952f94276eA5111442`](https://eth.blockscout.com/address/0x93c931278A2aad1916783F952f94276eA5111442) | [`0x8AB0cBB793Eaa56f2395a2890370f4C75344fB93`](https://eth.blockscout.com/address/0x8AB0cBB793Eaa56f2395a2890370f4C75344fB93) |
| `figment` | `kms` | [`0x8a3Bb2a9B28dAD4230a6dfE17124C398eA6416BF`](https://eth.blockscout.com/address/0x8a3Bb2a9B28dAD4230a6dfE17124C398eA6416BF) | [`0x547d30673d77c941394762A248d1fE4457c414d1`](https://eth.blockscout.com/address/0x547d30673d77c941394762A248d1fE4457c414d1) |
| `fireblocks` | `kms` | [`0xF1BA887932d7559B3b00a58fE92F36CA8D7751d3`](https://eth.blockscout.com/address/0xF1BA887932d7559B3b00a58fE92F36CA8D7751d3) | [`0x18DD7055C2bdE33d759eC34166717f8183EEC5F8`](https://eth.blockscout.com/address/0x18DD7055C2bdE33d759eC34166717f8183EEC5F8) |
| `infstones` | `kms` | [`0x80c03b5be1417D18bAe68d5a1F0f2A97457b0C3c`](https://eth.blockscout.com/address/0x80c03b5be1417D18bAe68d5a1F0f2A97457b0C3c) | [`0x578c104483E8d5890807c4681d780D87daA97fBA`](https://eth.blockscout.com/address/0x578c104483E8d5890807c4681d780D87daA97fBA) |
| `layerzero` | `kms` | [`0x9b5Cd13b8eFbB58Dc25A05CF411D8056058aDFfF`](https://eth.blockscout.com/address/0x9b5Cd13b8eFbB58Dc25A05CF411D8056058aDFfF) | [`0xC0e0D29F8004624b6A6c204b2824e8Cb97cefb6b`](https://eth.blockscout.com/address/0xC0e0D29F8004624b6A6c204b2824e8Cb97cefb6b) |
| `ledger` | `kms` | [`0x78F597F1Dcf5dA536745558368c825654A1A044B`](https://eth.blockscout.com/address/0x78F597F1Dcf5dA536745558368c825654A1A044B) | [`0xdD7494fF830017d46Ab6341bC0A6883E6ebB50fa`](https://eth.blockscout.com/address/0xdD7494fF830017d46Ab6341bC0A6883E6ebB50fa) |
| `luganodes` | `coprocessor` | [`0xdD7fA0C796b3ca4fc1654F4eFFea5c4E9fF57a23`](https://eth.blockscout.com/address/0xdD7fA0C796b3ca4fc1654F4eFFea5c4E9fF57a23) | [`0x7A9683eD99a091eaEbcd30BBe3B112B3C888ed49`](https://eth.blockscout.com/address/0x7A9683eD99a091eaEbcd30BBe3B112B3C888ed49) |
| `omakase` | `kms` | [`0xff54739b16576FA5402F211D0b938469Ab9A5f3F`](https://eth.blockscout.com/address/0xff54739b16576FA5402F211D0b938469Ab9A5f3F) | [`0x3fB773DB5C038fE44517bE5594F31a4c08ea53d4`](https://eth.blockscout.com/address/0x3fB773DB5C038fE44517bE5594F31a4c08ea53d4) |
| `openzeppelin` | `kms` | [`0x75355a85c6FB9df5f0C80FF54e8747EEe9a0BF57`](https://eth.blockscout.com/address/0x75355a85c6FB9df5f0C80FF54e8747EEe9a0BF57) | [`0x3b4bc79e4C9FA1c8392C07b5dc92Bba21bc8164d`](https://eth.blockscout.com/address/0x3b4bc79e4C9FA1c8392C07b5dc92Bba21bc8164d) |
| `p2p` | `coprocessor` | [`0xdB4FE5977d4f78f251C0F821C18C1F7A16Ad3A5e`](https://eth.blockscout.com/address/0xdB4FE5977d4f78f251C0F821C18C1F7A16Ad3A5e) | [`0x42D147a2C569dd574c9C9433DF19877Bf3d9D435`](https://eth.blockscout.com/address/0x42D147a2C569dd574c9C9433DF19877Bf3d9D435) |
| `stake_capital` | `kms` | [`0xFf021fB13cA64e5354c62c954b949a88cfDEb25E`](https://eth.blockscout.com/address/0xFf021fB13cA64e5354c62c954b949a88cfDEb25E) | [`0xAc3657a9C6C4782e65c99928eae983ACeD3f1479`](https://eth.blockscout.com/address/0xAc3657a9C6C4782e65c99928eae983ACeD3f1479) |
| `unit410` | `kms` | [`0xFCAA267679B8364957560d7420E66Bb012013091`](https://eth.blockscout.com/address/0xFCAA267679B8364957560d7420E66Bb012013091) | [`0x535eD1FB1E64c184D089a7952EE6C5D69f444061`](https://eth.blockscout.com/address/0x535eD1FB1E64c184D089a7952EE6C5D69f444061) |
| `zama` | `coprocessor` | [`0x5c9401fdA261fDb97188126e130e001DB38F1310`](https://eth.blockscout.com/address/0x5c9401fdA261fDb97188126e130e001DB38F1310) | [`0x7481d48C58D026D55398C01D293177ef5ff398e3`](https://eth.blockscout.com/address/0x7481d48C58D026D55398C01D293177ef5ff398e3) |
| `zama` | `kms` | [`0x8305d7c59886462B04C71Ecc5c5C331520C2a8E4`](https://eth.blockscout.com/address/0x8305d7c59886462B04C71Ecc5c5C331520C2a8E4) | [`0xF69d04E529E3EC4d12Da9617110F48378B1d0CE1`](https://eth.blockscout.com/address/0xF69d04E529E3EC4d12Da9617110F48378B1d0CE1) |

### Governance

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `GOV_MULTISIG` | `aragon_multisig_plugin` | [`0xE43c73aAb2b6aBBad6d0461997ce1cfea5ABe66f`](https://eth.blockscout.com/address/0xE43c73aAb2b6aBBad6d0461997ce1cfea5ABe66f) | Has execution permission on PROTOCOL_DAO. |
| `GOVERNANCE_OAPP_SENDER_TO_GATEWAY` | `layerzero_oapp_sender` | [`0x1c5D750D18917064915901048cdFb2dB815e0910`](https://eth.blockscout.com/address/0x1c5D750D18917064915901048cdFb2dB815e0910) | Sends governance messages from Ethereum to Gateway Mainnet via LayerZero |
| `PROTOCOL_DAO` | `aragon_dao` | [`0xB6D69D5F334d8B97B194617B53c6aB62f8681Ef3`](https://eth.blockscout.com/address/0xB6D69D5F334d8B97B194617B53c6aB62f8681Ef3) | Primary Aragon governance DAO on Ethereum. It holds ownership of the protocol contracts on Ethereum. |
| `SETUP_MULTISIG` | `aragon_multisig_plugin` | [`0xBc860b6a4C860C5424B84A056E53ACFb2C99a38F`](https://eth.blockscout.com/address/0xBc860b6a4C860C5424B84A056E53ACFb2C99a38F) | Has execution permission on PROTOCOL_DAO |

### Pausing

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `PAUSER_SET_HOST` | `pauser_set` | [`0xbBfE1680b4a63ED05f7F80CE330BED7C992A586C`](https://eth.blockscout.com/address/0xbBfE1680b4a63ED05f7F80CE330BED7C992A586C) | Controls pausers for ACL_HOST and PAUSER_SET_WRAPPER. No owner of its own: pausers are managed by the owner of ACL_HOST (PROTOCOL_DAO). |
| `PAUSER_SET_WRAPPER` | `pauser_set_wrapper` | [`0x08940bC8944A17E64AA9F5398046ABc75bB26699`](https://eth.blockscout.com/address/0x08940bC8944A17E64AA9F5398046ABc75bB26699) | Controls pauser role on ZAMA_TOKEN |

### Fees

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `PROTOCOL_FEES_BURNER` | `protocol_fees_burner` | [`0xd0D284f995a0f2c33648E87bCe79ba04Fdaf8b82`](https://eth.blockscout.com/address/0xd0D284f995a0f2c33648E87bCe79ba04Fdaf8b82) | Burns protocol fees collected on Ethereum |

### FHEVM Protocol

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `ACL_HOST` | `fhevm_acl` | [`0xcA2E8f1F656CD25C01F05d0b243Ab1ecd4a8ffb6`](https://eth.blockscout.com/address/0xcA2E8f1F656CD25C01F05d0b243Ab1ecd4a8ffb6) | — |
| `CONFIDENTIAL_BRIDGE` | `fhevm_confidential_bridge` | [`0x38Ee554f5D9018e802814fD3A1EAF0BE904537C7`](https://eth.blockscout.com/address/0x38Ee554f5D9018e802814fD3A1EAF0BE904537C7) | Deployed as an empty proxy on 2026-11-24. |
| `FHEVM_EXECUTOR` | `fhevm_executor` | [`0xD82385dADa1ae3E969447f20A3164F6213100e75`](https://eth.blockscout.com/address/0xD82385dADa1ae3E969447f20A3164F6213100e75) | — |
| `HCU_LIMIT` | `fhevm_hcu_limit` | [`0x3b4da65e45Fda2CAa0285A735ab4361a44F171E2`](https://eth.blockscout.com/address/0x3b4da65e45Fda2CAa0285A735ab4361a44F171E2) | — |
| `INPUT_VERIFIER` | `fhevm_verifier` | [`0xCe0FC2e05CFff1B719EFF7169f7D80Af770c8EA2`](https://eth.blockscout.com/address/0xCe0FC2e05CFff1B719EFF7169f7D80Af770c8EA2) | — |
| `KMS_GENERATION_HOST` | `fhevm_kms_generation` | [`0xf102cC9A9D2174630c394f5b7B7D63104E348daa`](https://eth.blockscout.com/address/0xf102cC9A9D2174630c394f5b7B7D63104E348daa) | — |
| `KMS_VERIFIER` | `fhevm_kms_verifier` | [`0x77627828a55156b04Ac0DC0eb30467f1a552BB03`](https://eth.blockscout.com/address/0x77627828a55156b04Ac0DC0eb30467f1a552BB03) | — |
| `PROTOCOL_CONFIG` | `fhevm_protocol_config` | [`0xD8236B57394f90726b26aB25D38CeAC776E1a7C4`](https://eth.blockscout.com/address/0xD8236B57394f90726b26aB25D38CeAC776E1a7C4) | — |

## Gateway (`gateway`)

### Token

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `ZAMA_OFT_GW` | `layerzero_oft` | [`0xcE762c7FDaac795D31a266B9247F8958c159c6d4`](https://explorer.mainnet.zama.org/address/0xcE762c7FDaac795D31a266B9247F8958c159c6d4) | — |

### Governance

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `ADMIN_MODULE` | `admin_module` | [`0x57f866b5E7Fb82Fb812Ed3D3C79cdB35E9e91518`](https://explorer.mainnet.zama.org/address/0x57f866b5E7Fb82Fb812Ed3D3C79cdB35E9e91518) | Trusted Safe module on Gateway; receives admin calls from GOVERNANCE_OAPP_RECEIVER |
| `GATEWAY_SAFE` | `gnosis_safe` | [`0x5f0F86BcEad6976711C9B131bCa5D30E767fe2bE`](https://explorer.mainnet.zama.org/address/0x5f0F86BcEad6976711C9B131bCa5D30E767fe2bE) | Governance address that holds ownership of the protocol contracts on Gateway. Only partially verified on Blockscout because verification of transparent proxy is not supported. |
| `GATEWAY_SAFE_L2_IMPLEM` | `safe_l2_implementation` | [`0x2E2eE70C4fD5a29b29113a29BB16d58939F6b7E2`](https://explorer.mainnet.zama.org/address/0x2E2eE70C4fD5a29b29113a29BB16d58939F6b7E2) | This is not the proxy. The implementation is unique and can be reused for deploying new safes. |
| `GATEWAY_SAFE_PROXY_FACTORY` | `safe_proxy_factory` | [`0x3Ec655dD0F874a61B595D672757A08Ce7d97e047`](https://explorer.mainnet.zama.org/address/0x3Ec655dD0F874a61B595D672757A08Ce7d97e047) | This is not the proxy. The proxy factory is unique and can be reused for deploying new safes. |
| `GOVERNANCE_OAPP_RECEIVER` | `layerzero_oapp_receiver` | [`0x10795261A06285D3718674a9Cf98Ea66F7C6A0c6`](https://explorer.mainnet.zama.org/address/0x10795261A06285D3718674a9Cf98Ea66F7C6A0c6) | Receives governance messages from Ethereum on Gateway |

### Pausing

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `PAUSER_SET_GATEWAY` | `pauser_set` | [`0x571ecb596fCc5c840DA35CbeCA175580db50ac1b`](https://explorer.mainnet.zama.org/address/0x571ecb596fCc5c840DA35CbeCA175580db50ac1b) | Controls pausers for GATEWAY_CONFIG, DECRYPTION, INPUT_VERIFICATION. No owner of its own: pausers are managed by the owner of GATEWAY_CONFIG (GATEWAY_SAFE). |

### Fees

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `FEES_SENDER_TO_BURNER` | `fees_sender_to_burner` | [`0xd9c00DbE2d5e3f64950a1258DABBC3e75697022A`](https://explorer.mainnet.zama.org/address/0xd9c00DbE2d5e3f64950a1258DABBC3e75697022A) | Sends fees from Gateway Mainnet to the burner on Ethereum |

### FHEVM Protocol

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `CIPHERTEXT_COMMITS` | `gateway_ciphertext_commits` | [`0xd82cF70FC102028cd01acB87D0E107780ae4F41F`](https://explorer.mainnet.zama.org/address/0xd82cF70FC102028cd01acB87D0E107780ae4F41F) | — |
| `DECRYPTION` | `gateway_decryption` | [`0x0f6024a97684f7d90ddb0fAAD79cB15F2C888D24`](https://explorer.mainnet.zama.org/address/0x0f6024a97684f7d90ddb0fAAD79cB15F2C888D24) | — |
| `GATEWAY_CONFIG` | `gateway_config` | [`0xDE537Be194777A56f8B19d14079E6a78249390ab`](https://explorer.mainnet.zama.org/address/0xDE537Be194777A56f8B19d14079E6a78249390ab) | — |
| `INPUT_VERIFICATION` | `gateway_input_verification` | [`0xcB1bB072f38bdAF0F328CdEf1Fc6eDa1DF029287`](https://explorer.mainnet.zama.org/address/0xcB1bB072f38bdAF0F328CdEf1Fc6eDa1DF029287) | — |
| `KMS_GENERATION` | `gateway_kms_generation` | [`0x290947F9fed2d91fdB22f35E162aDfA744b7aEe3`](https://explorer.mainnet.zama.org/address/0x290947F9fed2d91fdB22f35E162aDfA744b7aEe3) | — |
| `MULTICHAIN_ACL` | `gateway_multichain_acl` | [`0x055d9FD50a612A9027716ec8db663E7D68562468`](https://explorer.mainnet.zama.org/address/0x055d9FD50a612A9027716ec8db663E7D68562468) | — |
| `PROTOCOL_PAYMENT` | `gateway_protocol_payment` | [`0x7E179E45E5fe0a21015Be25185363B4F2F2F7e89`](https://explorer.mainnet.zama.org/address/0x7E179E45E5fe0a21015Be25185363B4F2F2F7e89) | — |

## HyperEVM (`hyper_evm`)

### Token

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `HYPERLIQUID_COMPOSER` | `lz_composer` | [`0x7B19Dc1d968756D895f7aA4273e174D45F8C87F0`](https://hyperevmscan.io/address/0x7B19Dc1d968756D895f7aA4273e174D45F8C87F0) | lzCompose pattern — enables single-step bridging from Ethereum to HyperCore |
| `ZAMA_OFT_HYPEREVM` | `layerzero_oft` | [`0x43cdd2cCbeB38Eb62fDf54e17aFBabf450ebBB01`](https://hyperevmscan.io/address/0x43cdd2cCbeB38Eb62fDf54e17aFBabf450ebBB01) | — |

### Governance

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `HYPEREVM_OFT_SAFE` | `gnosis_safe` | [`0x0d66642a5Bc6E32e013f47E08f9db9bDb1268827`](https://hyperevmscan.io/address/0x0d66642a5Bc6E32e013f47E08f9db9bDb1268827) | Only owns ZAMA_OFT_HYPEREVM. |

## Polygon (`polygon`)

### Governance

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `POLYGON_DAO` | `aragon_dao` | [`0x5765618096d7Ac414583b43007115Da5c7e7FE27`](https://polygon.blockscout.com/address/0x5765618096d7Ac414583b43007115Da5c7e7FE27) | Aragon governance DAO on Polygon. |
| `POLYGON_MULTISIG` | `aragon_multisig_plugin` | [`0x316F87F46041AADf1C481a1d13D3229606EF4365`](https://polygon.blockscout.com/address/0x316F87F46041AADf1C481a1d13D3229606EF4365) | Has execution permission on POLYGON_DAO. |

### Pausing

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `POLYGON_PAUSER_SET_HOST` | `pauser_set` | [`0x96901aEaf7d2Aa81FaC70218c011fbe96E21640d`](https://polygon.blockscout.com/address/0x96901aEaf7d2Aa81FaC70218c011fbe96E21640d) | Controls pausers for POLYGON_ACL_HOST |

### FHEVM Protocol

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `POLYGON_ACL_HOST` | `fhevm_acl` | [`0x6737F17e31cf26a1b62fb0362acC5a16CB156F49`](https://polygon.blockscout.com/address/0x6737F17e31cf26a1b62fb0362acC5a16CB156F49) | — |
| `POLYGON_CONFIDENTIAL_BRIDGE` | `fhevm_confidential_bridge` | [`0xd3c8B70A343d8C4F5C688CF74853c73A9e124bff`](https://polygon.blockscout.com/address/0xd3c8B70A343d8C4F5C688CF74853c73A9e124bff) | Deployed as an empty proxy on 2026-11-24. |
| `POLYGON_FHEVM_EXECUTOR` | `fhevm_executor` | [`0xAB0075E77fe06083f52bdf10e2ccDB3712483057`](https://polygon.blockscout.com/address/0xAB0075E77fe06083f52bdf10e2ccDB3712483057) | — |
| `POLYGON_HCU_LIMIT` | `fhevm_hcu_limit` | [`0x226cf23556E59e3284c3c7705868478746D338af`](https://polygon.blockscout.com/address/0x226cf23556E59e3284c3c7705868478746D338af) | — |
| `POLYGON_INPUT_VERIFIER` | `fhevm_verifier` | [`0xf40BD204B035522EaAc8E5afAdc55113Acac96ca`](https://polygon.blockscout.com/address/0xf40BD204B035522EaAc8E5afAdc55113Acac96ca) | — |
| `POLYGON_KMS_VERIFIER` | `fhevm_kms_verifier` | [`0x14e609595474874Dd6b6128376E336EfADfdBE37`](https://polygon.blockscout.com/address/0x14e609595474874Dd6b6128376E336EfADfdBE37) | — |
| `POLYGON_PROTOCOL_CONFIG` | `fhevm_protocol_config` | [`0x17f62Ab3A1Ea519703cD597410147A30Fa1a7f1e`](https://polygon.blockscout.com/address/0x17f62Ab3A1Ea519703cD597410147A30Fa1a7f1e) | — |

## Solana (`solana`)

### Token

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `ZAMA_OFT_ESCROW_SOL` | `solana_account` | [`22tZd8TXQGuTXEitCqxVKacdY2TAdjydsKJCFEC8jyuH`](https://explorer.solana.com/address/22tZd8TXQGuTXEitCqxVKacdY2TAdjydsKJCFEC8jyuH) | — |
| `ZAMA_OFT_PROGRAM_SOL` | `solana_program` | [`A8W6AL4JhE4EDDcfXZ1Q8vQpwp83AnPj4UZ6y86gVFKN`](https://explorer.solana.com/address/A8W6AL4JhE4EDDcfXZ1Q8vQpwp83AnPj4UZ6y86gVFKN) | LayerZero OFT program — contains the bridging and LZ configuration logic |
| `ZAMA_OFT_SOL` | `layerzero_oft_solana` | [`4Zp52aF4hZi9fzH19xpbWKYKQvgLyCN67KFbrQDqeTKh`](https://explorer.solana.com/address/4Zp52aF4hZi9fzH19xpbWKYKQvgLyCN67KFbrQDqeTKh) | This is the SPL token logic used by exchanges and wallets |
| `ZAMA_OFT_STORE_SOL` | `solana_account` | [`H9UdnuUqDJ5RV2GguybxsQb7CBQN7kQGBpKxk2dzQzx3`](https://explorer.solana.com/address/H9UdnuUqDJ5RV2GguybxsQb7CBQN7kQGBpKxk2dzQzx3) | LayerZero-specific OFT store account |

### Governance

| Contract | Type | Address | Notes |
| -------- | ---- | ------- | ----- |
| `SOLANA_OFT_SQUADS_VAULT_ID` | `squads_vault` | [`G9jXsKZ2XXfNEks2dmouKiJJFBWcn8SQHmMkcy3TUVf5`](https://explorer.solana.com/address/G9jXsKZ2XXfNEks2dmouKiJJFBWcn8SQHmMkcy3TUVf5) | Only owns ZAMA_OFT_SOL. |
