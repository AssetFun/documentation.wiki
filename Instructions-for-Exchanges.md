ASSETFUN(AFT) is based on Graphene 2.0 framework, the basic protocol of account registration and transfer didn’t change. 

ASSETFUN mainnet is currently running smoothly.

Website: www.assetfun.org

Web wallet: https://assetfun.net

Command line wallet: please help yourself to build the wallet from source code

The following are instructions of relevant interfaces like deposit, transaction confirmation and withdrawal needed for listing on exchange. The interfaces are same as BitShare 2.0.

## First, environmental preparation

### 1. Witness machine deploy

   * Operating system: ubuntu16.04
   * CPU: Dual-core
   * Ram: At least 4G, 8G is better
   * Disk: At least 40G  

### 2.Deploy command line wallet

  <1>Start with interaction

Eg: 

```
./cli_wallet --chain-id=1f17d122a5f217003d9210be64840aa2dcdc67c1bfeda363f1565b637900dec1 --server-rpc-endpoint=ws://127.0.0.1:11011
```

   <2>Start with backstage daemon

Eg: 

```
nohup ./cli_wallet --wallet-file=/data/wallet.json --chain-id=1f17d122a5f217003d9210be64840aa2dcdc67c1bfeda363f1565b637900dec1 --server-rpc-endpoint=ws://127.0.0.1:11011 --rpc-endpoint=0.0.0.0:11014 -d 2>&1 >> log/wallet.log &
```

It would be better to start with interaction and create a wallet before you start it with backstage daemon. (cli_wallet will create a wallet after private key imported). 

After creating an account by faucet on web, you can import accounts by import private key.

### 3.Pre-register the faucet (registrar) account and import the account into command line wallet. 

Eg: 

    import_key platform-register001 5KC6UcDvcaviq2nLPYtmpVFH5PgAueXrngF6vpVw8jVFaGp4FDX

### 4.Upgrade the registered service provider account to lifetime member

    upgrade_account platform-register001 true

### Skip step 3 and 4 if you don’t need to register account online.


## Second, the RPC interface of command line wallet

### 1.Check and unlock the wallet

  <1>Check if the wallet is locked

      is_locked: locked return is true, unlocked return is false

  <2>Unlock wallet: 

      unlock(wallet password)

### 2.The interface of wallet address generating is used to generate test addresses(can also register test accounts on web wallet), two steps:

<1>suggest_brain_key

    suggest_brain_key

Enter: none

Return value: return private key pair, register_account will use public key, string of AFTxxx format. Eg: 

```
{
  "brain_priv_key": "TOPMAST MUTA NANE RHEEBOK WHAND SUIST BANTY BAD TINNERY OLDER WAFFLE ENGLOOM ANACARA CROUCH MIRACLE OOGLEA",
  "wif_priv_key": "5JhWXHVeHH5KJFVdtPmLYQELCxe7m8QABSZQsjTksJC476WMmoG",
  "pub_key": "AFT4yoAdbNz5xKE8NXbyJPGSrDmiysxqbKDfKijeGueLrjdwnJxPD"
}
```

   <2> register_account

```
register_account (string name, public_key_type owner, public_key_type active, string  registrar_account, string  referrer_account, uint32_t referrer_percent, bool broadcast = false); 
```

enter: 

       * @param name the name of the account, must be unique on the blockchain.  Shorter names
       *             are more expensive to register; the rules are still in flux, but in general
       *             names of more than 8 characters with at least one digit will be cheap.
       * @param owner the owner key for the new account
       * @param active the active key for the new account
       * @param registrar_account the account which will pay the fee to register the user
       * @param referrer_account the account who is acting as a referrer, and may receive a
       *                         portion of the user's transaction fees.  This can be the
       *                         same as the registrar_account if there is no referrer.
       * @param referrer_percent the percentage (0 - 100) of the new user's transaction fees
       *                         not claimed by the blockchain that will be distributed to the
       *                         referrer; the rest will be sent to the registrar.  Will be
       *                         multiplied by GRAPHENE_1_PERCENT when constructing the transaction.
       * @param broadcast true to broadcast the transaction on the network

Return: transaction with signature

Eg: 

```
    register_account test001 AFT5gQ6sEC6wiHByZCHGXi1KAXpFvn19dCKWjdGR7c42s7HU2Sqgn AFT5gQ6sEC6wiHByZCHGXi1KAXpFvn19dCKWjdGR7c42s7HU2Sqgn nathan nathan 0 true
```


### 3.The interface to query block information by block height

    get_block <block_number>

 Eg:

![](https://github.com/AssetFun/documentation/blob/master/pics/get_block.png)

transaction id(transaction _ids) and transactions(transactions) one by one in order.

### 4.The interface to acquire current block height

    info

Enter: none

Return: the basic info of chain, including chain id, block height etc.

Eg:

![](https://github.com/AssetFun/documentation/blob/master/pics/info.png)

### 5.transfer interface

```
   signed_transaction transfer(string from, string to, string amount, string asset_symbol, string memo, bool broadcast = false);
```

Enter:

       * @param from the name or id of the account sending the funds
       * @param to the name or id of the account receiving the funds
       * @param amount the amount to send (in nominal units -- to send half of a AFT, specify 0.5)
       * @param asset_symbol the symbol or id of the asset to send
       * @param memo a memo to attach to the transaction.  The memo will be encrypted in the 
       *             transaction and readable for the receiver. 
       * @param broadcast true to broadcast the transaction on the network

Return value: transaction wit signature

Eg:

    transfer nathan witness0 5000000 AFT "" true

![](https://github.com/AssetFun/documentation/blob/master/pics/transfer.png)

The transfer version below is also useful, it will return an extra transaction id

```
pair<transaction_id_type,signed_transaction> transfer2(string from,string to,string amount,string asset_symbol,string memo )；
```

### 6.acquiring account info

    get_account

Enter: account id or account name

Return: account object, including account name and account id

Eg:

![](https://github.com/AssetFun/documentation/blob/master/pics/get_account.png)

### 7.Acquiring the latest irreversible block to verify deposit confirmation.

<1>acquire the latest irreversible block

interface： get_dynamic_global_properties

Returned last_irreversible_block_num field is the latest irreversible block

![](https://github.com/AssetFun/documentation/blob/master/pics/get_dynamic.png)

<2>verify if the latest irreversible block and its last block contains deposit transaction info and confirms the transaction.

Traverse transactions and its operations. It is transfer operation when operation type is 0.

transactions field is array of transaction，operations field is array of[operation type, operation].

asset_id is the id of asset and 1.3.0 is the id of AFT. If this field is 1.3.0, it is about to transfer AFT.

Here is an entire transfer transaction:

![](https://github.com/AssetFun/documentation/blob/master/pics/transfer_explain_en.png)

Transaction and transaction id are stored in block as array one by one in order.

Transaction：

![](https://github.com/AssetFun/documentation/blob/master/pics/transactions.png)

Transaction id：

![](https://github.com/AssetFun/documentation/blob/master/pics/transaction_ids.png)

Below is a block info example that contains multiple transactions.

```
unlocked >>> get_block 71799
{
  "previous": "000118768d695dc4572d8ffbb62692a79a6bedd4",
  "timestamp": "2017-11-28T10:51:12",
  "witness": "1.6.16",
  "transaction_merkle_root": "baf5f2ab9d7bf83eb99bc84fa1df9faf9ffd8c1d",
  "extensions": [],
  "witness_signature": "202ccc37523c772e1ba9ad3160bf40d3f769eb78d7ff2963eaf942698fa20d66f46dbc592c041bd916df33ddca6831317a88e305f681837e23601266125371dc35",
  "transactions": [{
      "ref_block_num": 6262,
      "ref_block_prefix": 3294456205,
      "expiration": "2017-11-28T10:51:30",
      "operations": [[
          0,{
            "fee": {
              "amount": 127812500,
              "asset_id": "1.3.0"
            },
            "from": "1.2.17",
            "to": "1.2.18",
            "amount": {
              "amount": "100000000000",
              "asset_id": "1.3.0"
            },
            "memo": {
              "from": "AFT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
              "to": "AFT8chuRAyv4XPUZucqxKTvTMugMgq2J5uvagzXsRwLzNwhKW5CAL",
              "nonce": "5910234577372152825",
              "message": "5f5cdece81012d155fe6688f80f427c8"
            },
            "extensions": []
          }
        ]
      ],
      "extensions": [],
      "signatures": [
        "20513fa8586024bd55eacf44fa55b6c497e82b346502d367163c381d8cdbf6ab123cad790ea281464b4f862aa09dc63bcd3885e712ee398861fac1f3745e3d7b30"
      ],
      "operation_results": [[
          0,{}
        ]
      ]
    },{
      "ref_block_num": 6262,
      "ref_block_prefix": 3294456205,
      "expiration": "2017-11-28T10:51:30",
      "operations": [[
          0,{
            "fee": {
              "amount": 127812500,
              "asset_id": "1.3.0"
            },
            "from": "1.2.17",
            "to": "1.2.18",
            "amount": {
              "amount": "100000000000",
              "asset_id": "1.3.0"
            },
            "memo": {
              "from": "AFT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
              "to": "AFT8chuRAyv4XPUZucqxKTvTMugMgq2J5uvagzXsRwLzNwhKW5CAL",
              "nonce": "14196857891734816522",
              "message": "09fa49301a9c8e225d9178e12706ac83"
            },
            "extensions": []
          }
        ]
      ],
      "extensions": [],
      "signatures": [
        "1f49c93b7ebbed1742e15290dcffe2fade9186a7f549d99d59a1526dcbf2035bc469584f815b69d7ff30e2db2bcde404bab6fa52231a40326124d32aa246e5dc3c"
      ],
      "operation_results": [[
          0,{}
        ]
      ]
    },{
      "ref_block_num": 6262,
      "ref_block_prefix": 3294456205,
      "expiration": "2017-11-28T10:51:30",
      "operations": [[
          48,{
            "fee": {
              "amount": 100,
              "asset_id": "1.3.0"
            },
            "publisher": "1.2.20",
            "coin_id": "1.19.0",
            "prices": [[
                1511866080,{
                  "price": "981496999999",
                  "base": "USD",
                  "src": ""
                }
              ]
            ],
            "reset_price": false,
            "extensions": {}
          }
        ]
      ],
      "extensions": [],
      "signatures": [
        "1f0c3396c15788c753e138cac794d09d64cb45686fafab8c8e404ebb6d7f8c6a9333dca26a78b5fcb96867c1ed3e4af7e97ee46786f11c14d7e153105e28a64ad4"
      ],
      "operation_results": [[
          0,{}
        ]
      ]
    }
  ],
  "block_id": "00011877ede9e8c0ed425a79f2b274b4b59b4dcb",
  "signing_key": "AFT8chuRAyv4XPUZucqxKTvTMugMgq2J5uvagzXsRwLzNwhKW5CAL",
  "transaction_ids": [
    "2fefe7aaa4f7cbc89367fdafef9ed79192cddcfd",
    "9bd0295449439fd7fecdfaad351df14c7172e757",
    "2b61748720b97a1c024c14439c3336b9a28541f6"
  ]
}
```
