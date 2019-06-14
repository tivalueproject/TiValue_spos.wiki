# Introduction

TV Blockchain is focus on the core issue of blockchain industry: Scaling, and intend to solve it by consensus innovation and distributed database cloud platform.

The consensus of TV Blockchain is SPoS(Supernode PoS), which is based on supernode, supporting thousands of TPS, a high-performance, stable and secure blockchain fundamental,a next-generation DAO architecture.

TV Blockchain is capable of support High-Concurrency, Efficient-Index Blockchain data scene, and can support high-scale dapps orient to social, enterprises, and individuals.

The core of SPoS consensus mechanism, based on the cold minting technology, enables Supernode as a minting pool in the minting economy. Supernodes generate blocks to obtain rewards by receiving coin leased from TV coin holders. Unlike consensuses such as PoW, PoS, DPoS and so on, Supernodes in the SPoS system could be completely decentralized, and could therefore build a decent ecosystem where Supernodes and coin holders co-exist in harmony.

Supernodes has a fixed sequence to release block, making the block generating with high efficiency and stable block intervals, which can also incent the participation of community and result in a more decentralized deployment.Supposing 15 Supernodes in the beginning as designed, the system keeps generating a block every 4 seconds, and each block produces 2 TV coins. So the total generation is 43200 TV coins every day. So each Supernode will generate 2880 TV coins every day, and all Supernodes are the same.

Coin holders could lease their TV coins to any Supernode candidates through the leasing function of TV wallet (the TV coins are still in the holder's wallet at this time, supported by the cold minting technology of SPoS). As a minting pool, the Supernode starts to mint TV coins using leased coins and generates blocks to obtain coin rewards. The obtained rewards will be proportionally distributed to TV coin holders according to leased number and time of TV coins.

TV COLD WALLET and HOT WALLET are both provided to keep and lease TV coins. The key feature of wallet including coin transfer, coin collection, coin leasing and cancel leasing. Multiply address account is also supported. The COLD WALLET can be monitored and can be used to sign transactions.

钛链希望从共识算法创新和分布式数据库云平台的角度解決当前区块链行业发展的核心问题之:规模化可扩展性。

钛链采用最新的SPoS共识机制，该机制基于超级节点构建，在主链扩展后可以支持数千TPS，是高性能、稳定且安全的区块链底层，新一代区块链自我治理结构。

钛链在分布式存储方面拥有支持高并发、高效索引等区块链数据使用场景的能力，可以支撑未来大规模面向社会、企业、个人的去中心化应用。

钛链所采用的SPoS机制，其核心是基于冷铸币技术，将超级节点作为铸币经济中的铸币池，通过获得持币者的币租赁权来进行铸币从而产生区块获取奖励。不同于Pow、Pos、DPos等共识机制，SPos的超级节点可以做到完全去中心化，同时超级节点和持币用户之间共生共存为一个良性生态。

各超级节点按预定顺序依次产生区块，从而保证出块的高效性和出块时间的稳定。同时可提高钛链社区的参与感和部署节点的去中心化。目前所有节点每4秒产生一个区块，每个区块产生2枚TV币的奖励，每天总产量是43200个TV币。每个超级节点每天产生2880个TV币，所有超级节点均相同。

持有TV币的用户将自己手上的TV币通过钱包中的租赁功能租借给超级节点（此时TV币仍然在持币者钱包中，只是处于锁定状态），超级节点作为铸币池，使用租借过来的TV币开始铸币，产生区块获取奖励，然后再将获取的奖励按持币者所租赁过来的币量以及租赁时间占比进行分配。

基于此，钛链同时提供了冷钱包和热钱包用于TV币的存放及租赁。钱包功能包括基本的发送与接收、租赁与取消租赁，另外还支持多地址账户，并可以监控冷钱包以及使用冷钱包进行交易。

# Resources
* [TV Online Testnet Wallet](https://testwallet.t.top)
* [TV Online Mainnet Wallet](https://wallet.t.top)

# TiValue (TV) Applications

## TV Full Node
* Source Code: [TV Full Node](https://github.com/tivalueproject/TiValue_spos)
* Release: [TV Release](https://github.com/tivalueproject/TiValue_spos/releases)
### Testnet Installation and Configuration
* [[How to Install TV Testnet Node]]
* [[TV Testnet Node Configuration File]]
### Mainnet Installation and Configuration
* [[How to Install TV Mainnet Node]]
* [[TV Mainnet Node Configuration File]]
### Supernodes Deployment
* [[How to Deploy Supernodes in TiValue_spos]]
* [[如何在TiValue_spos中部署超级节点]]


## TV Web Wallet
* Source Code: [TV Web Wallet](https://github.com/tivalueproject/TVspos_webwallet)
* [[How to use TV web Wallet (English)]]
* [[如何使用TV web钱包客户端 (中文)]]
## TV Mobile Wallet
* Source Code: [TV Cold Wallet Android](https://github.com/tivalueproject/TVspos_Cold-Wallet_Android)
* [[TV Cold wallet tutorial (English)]](http://exp.t.top/download/Cold-wallet-tutorial.pdf)
* [[TV冷钱包使用教程 (中文)]](http://exp.t.top/download/冷钱包使用教程.pdf)
* Source Code: [TV Hot Wallet Android](https://github.com/tivalueproject/TVspos_Hot-Wallet_Android)
* [[TV Hot wallet tutorial (English)]](http://exp.t.top/download/Hot-wallet-tutorial.pdf)
* [[TV热钱包使用教程 (中文)]](http://exp.t.top/download/热钱包使用教程.pdf)


## Exchanges Related Documents
* [[Instructions for Exchanges]]
* [[交易所对接指南(中文)]]

## Other Tools for keys and wallet generation

* [Wallet Generator](https://github.com/tivalueproject/TVspos_wallet-generator)
* [pvtvspos](https://github.com/tivalueproject/pytvspos) SDK (Python version)
