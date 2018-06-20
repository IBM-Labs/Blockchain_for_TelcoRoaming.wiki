Welcome to the Blockchain_for_TelcoRoaming wiki!

# Short Name

Blockchain for Telco Roaming

# Short Description

Communications Service Providers (CSP) encounter several issues related to subscribers on roaming CSPs networks. They do not have clear visibility of their subscribers’ activity on the roaming network. Payment reconciliation for roaming customers takes time and requires the intermediation of third party clearing houses with attached costs. Fraud detection and prevention continue to be topics of relevance for most CSPs costing over USD 38 billion annually. 
Fraudulent subscribers could access the home CSP network while cloning the roaming subscribers identity.  Blockchain brings the CSPs on single Blockchain Hyperledger network which enables direct exchange of information with transactions that are immutable and executed based on consensus model using smart contract rules. This greatly improves the CSP’s visibility of the subscriber, enables quick payment reconciliation and reduces fraudulent transactions. 

# Offering Type

Blockchain

# Introduction

Communications Service Providers (CSP) encounter several issues related to subscribers on roaming CSPs networks. They do not have clear visibility of their subscribers’ activity on the roaming network. Payment reconciliation for roaming customers takes time and requires the intermediation of third party clearing houses with attached costs. Fraud detection and prevention continue to be topics of relevance for most CSPs costing over USD 38 billion annually. 
Fraudulent subscribers could access the home CSP network while cloning the roaming subscribers identity.  Blockchain brings the CSPs on single Blockchain Hyperledger network which enables direct exchange of information with transactions that are immutable and executed based on consensus model using smart contract rules. This greatly improves the CSP’s visibility of the subscriber, enables quick payment reconciliation and reduces fraudulent transactions. 
 
# Author

By [Amandeep Singh](https://www.linkedin.com/in/amandeep-singh-a095ba36/)
   [Janki Vora]()
   [Luca Marchi]()
   [Mathews Thomas]()
   [Mike Alexander]()
   [Sharath Prasad]()
   [Utpal Mangla]()

# Code

* https://github.com/IBM/Blockchain_for_TelcoRoaming

# Demo

https://youtu.be/k4lFeVWIuIA

# Video

https://youtu.be/enGDBnOFV60

# Overview
This Blockchain Hyperledger composer project is to create a Hyperledger fabric with smart contracts that governs the transactions between the CSPs acting as home operator and roaming partners to track the activities of the mobile users on the network.

The solution covers four use cases:
•	Identity Management: When a subscriber gets on Roaming Partner’s network, the roaming partner determines this is a visitor from Home Operator. This takes place via transactions of the subscriber information exchange on the Blockchain network. They subscriber is then authenticated and registered based on the smart contract.
•	Billing: The roaming subscriber initiates a voice call on the roaming network. This transaction is recorded on the Blockchain network. Call ends and the call duration is recorded on Blockchain transaction. Based on the smart contract rules, the charges are set and payment is recorded from Home operator to Remote partner instantaneously based on the consensus model and shared ledger technology. This avoids involvement of any clearing houses, so there are no disputes between the parties involved.
•	Fraud: A mobile user with duplicate MSISDN to an existing registered one attempts to connect. When the subscriber goes through authentication phase, the user is easily identified and flagged for fraud. The home operator now has better and fast visibility on the roaming subscriber activities in the roaming network, due to direct and instantaneous access to the roaming transactions on the subscriber activities via Blockchain's shared ledger.
•	Overage: A roaming subscriber who is about to reach his overage limit for voice calls initiates a voice call on roaming network. Both the home and roaming operators being on the blockchain network have a better visibility on subscriber's usage information and the smart contract rules automatically triggers an overage notification to the subscriber.

The business value that is expected for client is as follows:
•	Automatic triggering of contract between home operator and roaming partners automatically enforcing contracts
•	Enables near instantaneous resolution of charges eliminating costly third party process like clearing houses
•	Equips repository of verifiable transactions between operators to resolve dispute
•	Effective identity management across CSP’s to mitigate roaming and subscription fraud
•	Real time alerting of overage issues of data / call between parties resulting in increased customer satisfaction.

Below is the ecosystem behind the solution:
![Business Network](https://github.com/IBM/Blockchain_for_TelcoRoaming/blob/master/images/bc_roaming_archi.png)

The business network definition consists of model (.cto) , transaction functions (.js) and access control list (.acl) files packaged into the chaincode archive file (.bna). This can be developed and tested using Hyperledger Playground as part of Hyperledger Development tools and then is exported and deployed to a Hyperledger Fabric Network. A composer rest server is than deployed which generates the rest-apis that are used to interact with the Blockchain network and invoke and query transactions.


# Flow

![Application Workflow](https://github.com/IBM/Blockchain_for_TelcoRoaming/blob/master/images/archi.png)
The flow below describes the steps to follow when creating the block chain components of the solution.  Please note that a separate UI and additional backend components are needed which are not highlighted below.

Link to diagram --> https://ibm.ent.box.com/file/295616173483

1. Install Hyperledger Composer development tools
2. Configure and start Hyperledger Fabric network
3. Generate the Business Network Archive file
4. Deploy the Business Network Archive using Composer Playground
5. (Alternative method) Deploy the Business Network Archive on Hyperledger Composer running locally


## Included components

* [Hyperledger Fabric](https://hyperledger-fabric.readthedocs.io/): Hyperledger Fabric is a platform for distributed ledger solutions underpinned by a modular architecture delivering high degrees of confidentiality, resiliency, flexibility and scalability.

* [Composer Playground](xxxxxx): xxxxx

## Featured technologies

* [Blockchain](https://en.wikipedia.org/wiki/Blockchain): A blockchain is a digitized, decentralized, public ledger of all transactions in a network.

* Containers

* Cloud

# Blog

Blockchain in Telecommunications

Blockchain is being used by telecommunications companies to address a variety of areas including managing the supply chain, improve the ad sales process and provide specific services such as identity management built on top of blockchain.  An area that we are working with several customers is to manage a customer who roams across different networks.  This problem is applicable to blockchain given the challenges it poses: There are multiple parties involved in roaming so transparency and veracity of the data is difficult, fraud is much more difficult to detect given the different networks involved, settlement of bills between the parties takes longer and bill shock is more prevalent as customer often do not realize they are roaming in another providers network
IBM is currently working with several customers to help them better address the challenges around roaming. Blockchain provides several benefits 
• Consensus – All the CSP’s agree that a roaming call is valid
• Provenance – Primary CSP and relevant participants knows where the subscribers is and how subscriber is moving
• Immutability – No participant can tamper with a transaction once it’s agreed. If a transaction was in error then a new transaction must be used to reverse the error, with both visible
• Finality – There is one place for all participants to determine the where a subscriber is 
The following links provide some details on how IBM is using Blockchain for Roaming and with different industries: https://www-935.ibm.com/services/us/gbs/thoughtleadership/blockchaintelco/, https://www.ibm.com/blockchain/industries/


# Links
* [New to Blockchain](https://www.ibm.com/blockchain/what-is-blockchain.html)
* [Read about Hyperledger Fabric](https://hyperledger-fabric.readthedocs.io/en/release-1.1/)
* [Create and deploy Blockchain Network using Fabric SDK for Node.js](https://developer.ibm.com/code/patterns/explore-hyperledger-fabric-through-a-complete-set-of-apis/)
* [Manage your deployed Blockchain Network with Hyperledger Composer](https://hyperledger.github.io/composer/latest/managing/managingindex)
* [Hyperledger Fabric SDK Java](https://github.com/hyperledger/fabric-sdk-java)



