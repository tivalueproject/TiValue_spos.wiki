# Instructions for Exchanges
The purpose of this document is to describe how to interface your exchange with the TiValue_spos (TV) blockchain step-by-step.

交易所对接指南(中文版)点击[这里](https://github.com/tivalueproject/TiValue_spos/wiki/%E4%BA%A4%E6%98%93%E6%89%80%E5%AF%B9%E6%8E%A5%E6%8C%87%E5%8D%97%28%E4%B8%AD%E6%96%87%29)

# Preparation

## Hardware

In current stage, the standard hardware requirement is VPS with 2 CPU, 16GB of RAM and 512GB HDD.

The recommend requirement is Amazon Web Services (AWS) i3 large.

## Software

### Operating System

All Java 1.8 and Python runnable operating system are supported (including Ubuntu, CentOS, MacOS, Windows etc.).

The recommended operating system is **Ubuntu 16.04 LTS** (or above).

In this instruction, we'll take Ubuntu 16.04 for instance.

### Service installation

First of all, update the repository

```shell
$ sudo apt-get update
```

Install Java in your machine

```shell
$ sudo apt-get install openjdk-8-jdk
```

Check Java version (remove the old version Java if needed).

```shell
$ java -version
openjdk version "1.8.0_181"
OpenJDK Runtime Environment (build 1.8.0_181-8u181-b13-0ubuntu0.16.04.1-b13)
OpenJDK 64-Bit Server VM (build 25.181-b13, mixed mode)
```

Install Scala Build Tool (SBT) if you want to compile v systems node project

```shell
$ echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823
$ sudo apt-get update
$ sudo apt-get install sbt
```

Install Unzip and Git if your machine do not have this tool.

```shell
$ sudo apt-get install unzip
$ sudo apt-get install git-core
```

## Start TV full node

### Step 1: Prepare

There is two ways to prepare to node program file. Choose the solution as you want.

#### Download source code and Compile (Method 1)

Download source code from GitHub.

```shell
$ git clone https://github.com/tivalueproject/TiValue_spos.git
$ cd TiValue_spos
```

Then compile by SBT. If you want to compile TestNet TV node,

```shell
# Compile TestNet TV node
$ sbt -Dnetwork=testnet packageAll
```

Or otherwise, if you want to compile MainNet TV node,

```shell
# Compile MainNet TV node
$ sbt packageAll
```

The compiled JAR file will be located at **target/tv-all-[version].jar**. Copy to your own path as you want. For example,

```shell
$ mkdir ../tv-node
$ cp target/tv-all-*.jar ../tv-node/tv-all.jar
$ cd ../tv-node
```


#### Download compiled file (Method 2)

If you do not want to compile souce code, you could download the lastest JAR from https://github.com/tivalueproject/TiValue_spos/releases as well.

Choose **tv-all-[version].jar** and save to your own path as you want.

### Step 2: Configuration

Set your configuration file.

```
# TV node settings
vsys {
  # Path Settings
  directory = <system data & wallet data folder path>
  data-directory = <block data folder path>

  # Application logging level. Could be DEBUG | INFO | WARN | ERROR. Default value is INFO.
  logging-level = INFO
  # P2P Network settings
  network {
    known-peers = ["<peer ip>:<peer port>"]
    black-list-residence-time = 30s
    peers-broadcast-interval = 5s
    connection-timeout = 30s
    # Network address to bind to
    bind-address = "0.0.0.0"
    # Node name to send during handshake. Comment this string out to set random node name.
    # node-name = "My MAINNET node"
    # String with IP address and port to send as external address during handshake. Could be set automatically if uPnP is enabled.
    declared-address = "localhost:9121"
  }
  # Wallet settings
  wallet {
    # Password to protect wallet file
    password = ""
    # Wallet seed as string
    # seed = ""
  }
  # Blockchain settings
  blockchain.type = TESTNET   # Should be TESTNET or MAINNET
  # Matcher settings
  matcher.enable = no
  # Minter settings
  miner {
    enable = yes
    offline = no
    quorum = 1
    generation-delay = 1s
    interval-after-last-block-then-generation-is-allowed = 120h
    tf-like-scheduling = no
    # Left to empty as default to minter address
    reward-address = ""
  }
  # Node's REST API settings
  rest-api {
    # Enable/disable node's REST API
    enable = yes
    # Network address to bind to
    bind-address = "0.0.0.0"
    # Hash of API key string
    api-key-hash = "your own api key's hash"
  }
  checkpoints.public-key = "A9MX22tXpNdTTx5wBf3CunZz299c1nnca6kH3MzL312L"
}
```
#### Some key points of configuration
* The **directory** and **data-directory** should be set to your own path. For **data-directory**, we suggest you mount a large disk and set the directory to this disk.

* It is better to choose more than 3 peers to fill the **known-peers** field. You could check known-peers via V explorer. Some known-peers for current reference:

	```
	# For TestNet
	known-peers = ["114.116.146.7:9123"]
	# For MainNet (contact us to get more known peers)
	known-peers = ["47.245.58.52:9121","47.112.133.6:9121","47.97.253.179:9121","47.75.189.4:9121","59.110.138.177:9121","114.116.152.233:9121","47.74.2.221:9121","47.104.199.127:9121","47.96.157.181:9121"]
	```

* The **blockchain.type** should be filled with TESTNET or MAINNET.

* For security reason, it is better to set you own **api-key-hash**. You could check the hash by this command

	```
	curl -X POST -d '<input your api key>' 'http://114.116.146.7:9122/utils/hash/secure'
	```

* Finnaly, we save the file, for example name it as "tv.conf".

### Step 3: Run

```shell
$ screen -S tv-node
$ sudo java -jar tv-all*.jar tv.conf
```

Detach your screen by `Ctrl + A + D` .

To inspect the screen

```shell
$ screen -x tv-node
```

## Full Node API Operation

Security warning: Every full node provides RESTful API for interaction with chain. The RESTful API service will use port 9122. For security reason, we suggest the exchange modify firewall rule and **not open 9122 in public network**, only for internal network using. To make communication among the nodes easy and smooth, please keep port 9121 (mainnet) and 9123 (testnet) opening in public.

You could use the following method to call APIs.

### Use Python SDK

If you use python to do integration, we strongly suggest you use [pvtvspos](https://github.com/tivalueproject/pytvspos) project. The pytvspos specification is [here](https://github.com/tivalueproject/pytvspos/wiki/PYTVSPOS-User-Guide-Specification-%28English%29).

### Use Swagger

You could open ```http://<full node ip>:9122``` in browser to find all APIs you can use.

### Use cURL

#### Step 1: Prepare

Install curl for post http request if you do not have curl.

```shell
$ sudo apt-get install curl
```

To test connection, you could use

```shell
$ curl -X GET 'http://<full node ip>:9122/blocks/height'
```

If success, you will get more or less like the following response:

```
{
  "height": 2001357
}
```

#### Step 2: Create wallet

Use HTTP POST to call /addresses API.

```shell
$ curl -X POST --header 'Accept: application/json' --header 'api_key: <full node api key>' 'http://<full node ip>:9122/addresses'
```

If wallet is created, you will get address of the wallet in response:

```
MAINNET:
{
  "address": "tvXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
}
TESTNET:
{
  "address": "u6XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
}
```

The created wallets will be stored in ```<block data folder path>/wallet/wallet.dat```. Remember to backup the file in schedule.
And you can recover a wallet from seed as well. To find the seed of wallet, use HTTP GET to call /addresses/seed/{address} with node API key. For example,

```shell
$ curl -X GET --header 'Accept: application/json' --header 'api_key:  <full node api key>' 'http://<full node ip>:9122/addresses/seed/tvXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
```

Response:

```
{
  "address": "tvXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
  "seed": "SEEDSEEDSEEDSEEDSEEDSEEDSEEDSEEDSEEDSEEDSEED"
}
```

Once you known the seed, you can recover the wallet by [wallet-generator](https://github.com/tivalueproject/TVspos_wallet-generator)

#### Step 3: Check address and balance

Use HTTP GET calling /addresses API to get all addresses:

```shell
$ curl -X GET 'http://<full node ip>:9122/addresses'
```

Response:

```
[
  "tvXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
  "tvYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY",
  "tvZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZ",
  "tvAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
  "tvBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
  "tvCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC"
]
```

As more and more wallets created, it is better to query the wallet address with number limit. You can use HTTP GET /addresses/seq/{from}/{to} to get any range of addresses. For example:

```shell
$ curl -X GET 'http://<full node ip>:9122/addresses/seq/1/5'
```

Response:

```
[
  "tvYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY",
  "tvZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZ",
  "tvAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
  "tvBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB"
]
```

To check balance of address, use HTTP GET to call /addresses/balance/details/{address}

```shell
$ curl -X GET 'http://<full node ip>:9122/addresses/balance/details/tvXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
```

Response:

```
{
  'address': 'tvXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX',
  'mintingAverage': 123456700000000,    # for minter used
  'regular': 100801100000000,       # regular balance
  'available': 100801100000000,     # available balance (regular - leased out)
  'effective': 100801100000000,     # effective balance (regular - leases out + leased in)
  'height': 215200
}
```

The ```available``` balance is the actual balance which wallet currently could use (100000000 = 1 TV).

#### Step 4: Make payment transaction

Use HTTP POST to call /vsys/payment API.

```shell
$ curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' --header 'api_key: <full node api key>' -d '{ \ 
   "amount": 100000000, \ 
   "fee": 10000000, \ 
   "feeScale": 100, \ 
   "sender": "tvXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX", \ 
   "attachment": "", \ 
   "recipient": "tvYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY" \ 
}' 'http://<full node ip>:9122/vsys/payment'
```

In request,

```amount``` is the payment amount. 100000000 = 1 TV.

```fee``` is the transaction fee. The mininum transaction fee is 10000000(0.1 TV).

```feeScale ``` currently is a fixed value. It should be 100.

```sender ``` is the sender wallet address.

```recipient ``` is the recipient wallet address.

```attachment ``` could be any text (max 140 characters) with base58 encoding.


Response:

```
{
  "type": 2,
  "id": "idaidaidaidaidaidaidaidaidaidaidaidaidaidaid",
  "fee": 10000000,
  "timestamp": 1557911060013288000,
  "proofs": [
    {
      "proofType": "Curve25519",
      "publicKey": "publicKeypublicKeypublicKeypublicKeypublicK0",
      "signature": "signaturesignaturesignaturesignaturesignaturesignaturesignaturesignaturesignaturesignat0"
    }
  ],
  "recipient": "tvYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY",
  "feeScale": 100,
  "amount": 100000000,
  "attachment": ""
}
```

#### Step 5: Check payment transaction

Use HTTP GET to call /transactions/address/{address}/limit/{limit} API. For example,

```shell
$ curl -X GET 'http://<full node ip>:9122/transactions/address/tvXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX/limit/3'
```

Response:

```
[
  [
    {
      "type": 2,
      "id": "idaidaidaidaidaidaidaidaidaidaidaidaidaidaid",
      "fee": 10000000,
      "timestamp": 1557911060013288000,
      "proofs": [
        {
          "proofType": "Curve25519",
          "publicKey": "publicKeypublicKeypublicKeypublicKeypublicK0",
          "signature": "signaturesignaturesignaturesignaturesignaturesignaturesignaturesignaturesignaturesignat0"
        }
      ],
      "recipient": "tvYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY",
      "feeScale": 100,
      "amount": 100000000,
      "attachment": "",
      "status": "Success",
      "feeCharged": 10000000
    },
    {
      "type": 4,
      "id": "idbidbidbidbidbidbidbidbidbidbidbidbidbidbid",
      "fee": 10000000,
      "timestamp": 1557911020003012000,
      "proofs": [
        {
          "proofType": "Curve25519",
          "publicKey": "publicKeypublicKeypublicKeypublicKeypublicK1",
          "signature": "signaturesignaturesignaturesignaturesignaturesignaturesignaturesignaturesignaturesignat1"
        }
      ],
      "feeScale": 100,
      "leaseId": "leaseIdleaseIdleaseIdleaseIdleaseIdleaseIdle",
      "status": "Success",
      "feeCharged": 10000000,
      "lease": {
        "type": 3,
        "id": "leaseIdleaseIdleaseIdleaseIdleaseIdleaseIdle",
        "fee": 10000000,
        "timestamp": 1557911000001012000,
        "proofs": [
          {
            "proofType": "Curve25519",
            "publicKey": "publicKeypublicKeypublicKeypublicKeypublicK1",
            "signature": "signaturesignaturesignaturesignaturesignaturesignaturesignaturesignaturesignaturesignat2"
          }
        ],
        "amount": 100000000,
        "recipient": "tvZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZ",
        "feeScale": 100
      }
    },
    {
      "type": 3,
      "id": "leaseIdleaseIdleaseIdleaseIdleaseIdleaseIdle",
      "fee": 10000000,
      "timestamp": 1557911000001012000,
      "proofs": [
        {
          "proofType": "Curve25519",
          "publicKey": "publicKeypublicKeypublicKeypublicKeypublicK1",
          "signature": "signaturesignaturesignaturesignaturesignaturesignaturesignaturesignaturesignaturesignat2"
        }
      ],
      "amount": 100000000,
      "recipient": "tvZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZ",
      "feeScale": 100,
      "status": "Success",
      "feeCharged": 10000000
    }
  ]
]
```

Some common id of transaction types:

```
2 = Payment transaction
3 = Lease transaction
4 = Cancel lease transaction
5 = Minting transaction
```

### Cold Wallet Payment Signature

To make sure asset is safty, the exchange collects coins from hot wallet and stores these coins in cold wallet. When user widthdraw coins, the exchange transfer out to user from cold wallet. To transfer out the coins from cold wallet, the key point is generating the payment signature. The steps can refer the `send_payment(...)` method of [account.py](https://github.com/tivalueproject/pytvspos/blob/master/account.py) in [pytvspos](https://github.com/tivalueproject/pytvspos).

And you can write your own program to generate payment signature as well. 
For example, if you want to send a payment which JSON format like this:

```
{
  "amount": 1000000000,
  "fee": 10000000,
  "feeScale": 100,
  "timestamp": 1547722056762119200,
  "recipient": "tvAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
  "senderPublicKey": "publicKeypublicKeypublicKeypublicKeypublicK3",
  "attachment": "HXRC"
}
```

Translate these fields into bytes:

```
type_id: 02
timestamp: 15 7a 9d 02 ac 57 d4 00
amount: 00 00 00 00 3b 9a ca 00
tx_fee: 00 00 00 00 00 98 96 80
fee_scale: 00 64
recipient: <the data decoded with base58 from recipient address>
length of attachment: 00 03
attachment: <the encoded attachment data with base58>

```

And then combine togather:

```
02 15 7a 9d 02 ac 57 d4 00 00 00 00 00 3b 9a ca 00 00 00 00 00 00 98 96 80 00 64 ...
```

Finally, we used ed25519 of [curve25519 library](https://github.com/tgalal/python-axolotl-curve25519) to signature. 

```
(the signature gained)
```

And then encode with base58 and put in `signature` field. 

```
{
  "amount": 1000000000,
  "fee": 10000000,
  "feeScale": 100,
  "timestamp": 1547722056762119200,
  "recipient": "tvAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
  "senderPublicKey": "publicKeypublicKeypublicKeypublicKeypublicK3",
  "attachment": "HXRC",
  "signature": "<the encoded signature data with base58>"
}
```

Pass this JSON to full node. And full node broadcasts to network with API `/vsys/broadcast/payment`.


## Tools for keys and wallet generation
* [Wallet Generator](https://github.com/tivalueproject/TVspos_wallet-generator) (Scala version, similar to BIP39)
* [pvtvspos](https://github.com/tivalueproject/pytvspos) SDK (Python version)