| 分类术语   | 代名词        | Block.one 定义 |
|-----------------|----------------|----------------------|
| Account账户      | 			   | 由本地或者自定义权限（由一个或者多个私钥和账户控制）指定的一个链上身份。 |
| Authority权限	  |          	   | 一个抽象的权限，代表了如何在现实中组织权限，这些权限跟一个个体或者一组个体绑定。|
|Block区块         | Blk            | 区块链的一个确定的单元。每个区块包含0个或者多个交易，以及和之前区块的密码学连接。一个区块是‘不可逆转的确认’，这是因为绝大多数产块者（Block Producer）都同意一个完整的区块包含了正确的交易。一旦一个区块经过不可逆转的确认后，它就成为了不可改变的区块链的永久的一部分。 |
| DAC             |                | Decentralized Autonomous Collective, or Decentralized Autonomous Corporation. Described in detail here (need link). 分布式自治公司。 |
| DAO             |                | Decentralized Autonomous Organization. 分布式自治组织。|
| Deferred Transaction | defTx | A transaction that is created by a smart contract for later execution at a specific future time. This future transaction can also create another future transaction to happen after itself. Thus, the deferred transaction opens the door to creating infinite loops. The user authorizing the deferred transaction must have the bandwidth to execute that future transaction (this is evaluated when it's scheduled), and the storage to store it until executed. |
| DLTs            |                |分布式账簿技术。一个分布式账簿（也被称作共享账簿或简称分布式账本技术）是
是在多个地点，国家或机构中传播的复制，共享和同步数字数据的共识 https://en.wikipedia.org/wiki/Distributed_ledger |
| DPoS            |                | Delegated Proof of Stake. Also, "Democracy as Proof of Stake."  DPos是一个许多共识机制的集成，例如，如何在确认产块者的问题上达成共识，如何确认交易和区块是否‘真实有效’，并且不可逆转的确认和处理。|
|Key pair 密钥对	  | keys		   | 一个公钥和它对应的私钥。 |
| larimer  BM的姓名 Daniel Larimer       |                | 基础货币EOS的1/1000，1 Larimer = 0.0001 EOS |
| Master Password主密码 | 			   |   用来解锁和加密钱包文件的密码。 |
| Action   行为      |            | 区块链的一个变化。一个或多个消息构成交易。 |   
| Non-Producing Node 非产块节点| |一个运行nodeos的全节点，仅用于自己观察和确认它自己的区块，维护它自己本地区块链的完整备份。一个在"备用池"中的非产块节点 ，可以通过投票成为产块节点。大多数非产块节点并没有在"备用池"中|
| Oracle 预言机         |                | " 在区块链和智能合约中，预言机是一个代理人，来发现和确认现实世界发生的事情并提交给区块链供智能合约来使用。" *[Source](https://blockchainhub.net/blockchain-oracles/)* |
| peer-to-peer点对点 | p2p | 点对点计算或联网是一种分布式应用程序体系结构，可在同级之间分配任务或工作负载。各个节点享有同样特权，在应用程序中等同参与者。这样可以说它们形成了一个点对点的节点网络。 https://en.wikipedia.org/wiki/Peer-to-peer |
| Permission    授权  |				   | 一个重量级的安全机制，它通过评估其签字权来确定一个消息是否被正确授权。 |
| Private Key	私钥  |    			   | 用来签署交易的密钥。|
| Public Key	 公钥 | pub key		   |  伴随交易传递的公开可用的密钥。|
| Scope 范围| |范围是合约中的一个数据区域。合约只能写入自己合同中的区域，但可以从任何合同的区域读取。正确的作用域允许事务对同一个合约并行运行，因为它们不写入相同的区域。范围不与帐户名称相混淆，但为了方便起见，合约可以使用相同的值。|
| Smart Contract 智能合约 |                |     一个智能合约是一个旨在促进，核实或加强合约谈判和履行的计算机协议。 |
| Standby Pool备用池 | | 一组约100个完整的节点，表达了希望被选为区块生产者的愿望，并且能够根据需要这样做。每当链需要用新的替换现有的BP时，新的一个从备用池中抽取. |
| Transaction  交易   | Tx, Txn        | 一个全或无的区块链状态改变。由一个或者多个消息构成。通常是智能合约的执行。
| Wallet钱包		  |  			   |  由客户端（比如eosc）生成和管理的一个加密文件，可以管理私钥，用安全的方法促进签署的交易，钱包可能处于开或者关两种状态。
  |
| Block Producer   产块者      | bp |  一个当前轮到的节点，为区块链产生即时的区块。或者一组节点的其中一个成员，被选举轮值。|                                
