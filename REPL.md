## Overview
The REPL is an interactive API enabling local users to execute various commands, execute transactions and get accounts and balances data. The REPL uses OS Services to execute commands and get back state data. Some commands are one-step commands, for example, get account coin balance and some may involve multiple interactive steps, for example, setup a POST commitment.
The REPL should load after node startup messages so it is available for usage from the command line that started the node.

### Implementation Nodes
The REPL is a front-end and should not implement any logic beyond handling of user input, executing an OS service with user input, and outputting data returned from OS services based on user input.

## REPL Commands

### Create Account
This interactive command is used to create a new local user account. The account is not stored in the blockchain state until funds are transferred to it by another account or by a smart contract. This is a multi-step interactive process where the user needs to input a passphrase for unlocking a local account. The command should allow the user to input a passphrase or to generate a strong random passphrase for the user. Refer to [Accounts](https://github.com/spacemeshos/go-spacemesh/wiki/accounts) for additional info. Once created, the account is set as the local account and will be automatically loaded in future app sessions.

Example usage:
```
$ create account
$ Generate passphrase (y/n)? y
$ Add account info (enter text or ENTER):Avive main Spacemesh account
> Account successfully created. 
> Account public id: GZsJqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLanf 
> Account info: Avive Main Spacemesh account.
> Account balance: 0 Meshcoins.
> Account secret passphrase: @>n4E*bR]qG3sPq874s
> IMPORTANT!!! Please secure your passphrase in a password locker such as 1Password and write it down on a piece of paper and store it in a safe place. 
> Losing your password means permanent lost access to your account and the account coins.
> Account unlocked.

REPL continues to POST setup here...
```



### Unlock Account
The account used by the node is the first local account in store or an account provided via a CLI param. This commands unlocks the current local user account. User must specify the correct account passphrase. Once unlocked, the node is able to execute transactions on behalf of the account and there's no need to supply the passphrase for every transaction call.

```
$ unlock account
> Account public id: GZsJqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLanf 
> Account info: Avive Main Spacemesh account.
> Account type: User account.
> Account balance: 2 Meshcoins (2*10^9 Meshcents).
> Account unlocked.
```

### Lock Account
Lock the local account. Once locked, user must unlock the account again or provide the passphrase when executing a transaction.

```
$ lock account
> Account public id: GZsJqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLanf 
> Account info: Avive Main Spacemesh account.
> Account balance: 2 Meshcoins (2*10^9 Meshcents).
> Account locked. You may unlock it using your passphrase.
```

### Account
Shows basic local account info about the local account if a local account exists.

```
$ account
> Local account not found. Create one? (y/n)

$ account
> Account public id: GZsJqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLanf 
> Account info: Avive Main Spacemesh account.
> Account balance: 2 Meshcoins (2*10^9 Meshcents).
> Account locked.
```

### Get Account Info
Get basic info about any Spacemesh account (user or smart contract) including the account's current coin balance, optional user provided account info string, account nonce (number of transactions) and additional account info. User needs to provide the account address.

```
$ account GZsJqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLanf
> Account info: Avive Main Spacemesh account.
> Account type: User account.
> Account balance: 2 Meshcoins (2*10^9 Meshcents).
> Account locked.
```

### Transfer coins between 2 accounts
This is a blockchain transaction. To execute a transaction account must be unlocked or user must provide local account passphrase if it is currently locked.

#### Unlocked local account
```
$ transfer coins
> Transfer coin from local account to another account.
$ Transfer from local account GZsJqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLanf ? (y/n)
$ Enter or paste destination account id: GXaBqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLaef
$ Enter Meshcoins amount to transfer: 0.1
> Transaction summary:
> From: GZsJqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLanf
> To: GXaBqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLaef
> Amount: 0.1 Meshcoins (100,000,000 Meshcents)
$ Confirm transaction (y/n): y
> Transaction submitted...
> Transaction confirmed.
$
```

#### Locked local account
```
$ transfer coins
> Transfer coin from local account to another account.
$ Transfer from local account GZsJqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLanf ? (y/n)
$ Enter or paste destination account id: GXaBqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLaef
$ Enter Meshcoins amount to transfer: 0.1
$ Enter local account passphrase: @>n4E*bR]qG3sPq874s
> Transaction summary:
> From: GZsJqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLanf
> To: GXaBqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLaef
> Amount: 0.1 Meshcoins (100,000,000 Meshcents)
$ Confirm transaction (y/n): y
> Transaction submitted...
> Transaction confirmed.
$
```

### Modify any CLI flag or param
We would like to allow users to modify any CLI flag or param that doesn't require a node restart. This is useful for testing. If param or flag requires node restart then notify the user and allow him to restart the node with the provided param value.

#### Updating a param that doesn't require a node restart:
```
$ set param b=5 c=8
> param b was successfully set to 5.
```

#### Updating a param that requires a node restart:
```
$ set param a=5
> Node needs to be restarted for your update.
> Restart node? (y/n): y
> Restarting node with a=5...
> Node restarted.
$ 
```

### Restart Node

Restart the node. User may optionally specify new CLI flags and params.
```
$ restart node
$ provide CLI flags and params or press ENTER for none: 
> Restarting node...
> Node restarted.
$
```

### Setup
Each local user need to have a proof of space time (POST) commitment in order to participate in the network as a validator. POST setup is a one time process. The POST setup is going to be triggered as soon as the user finishes creating a new local account. User may run the setup command again to modify his existing POST commitment. The POST commitment is per user account.

#### Setup with default settings
```
$ setup
> Spacemesh requires a minimum of 300GB of free disk space. 250GB are used for POST and 50GB are reserved for the computer state. You may allocate additional disk space for POST in 300GB increments. 
$ POST allocation (GB): 300
> Checking disk...
> Check completed - 350GB free space available.
> The initial POST process may take up to 48 hours to complete. Once completed your copy of Spacemesh will join the network and you will start earning validation coin awards. Please don't exit this app until this one-time setup is complete.
> Working... [------XXXXXXXX] - 3% done
> POST Successfully created. Welcome to Spacemesh :-)
$
```

#### Setup with modified POST allocation
```
$ setup
> Spacemesh requires a minimum of 300GB of free disk space. 250GB are used for POST and 50GB are reserved for the global computer state. You may allocate additional disk space for POST in 300GB increments. 
$ POST allocation (GB): 900
> Checking disk...
> Check completed - 950GB free space available.
> The initial POST process may take up to 48 hours to complete. Once completed your copy of Spacemesh will join the network and you will start earning validation coin awards. Please don't exit this app until this one-time setup is complete.
> Working... [------XXXXXXXX] - 3% done
> POST Successfully created. Welcome to Spacemesh :-)
$
```

## First Time User Experience
On first run, the REPL will prompt the user to create a new local user account and to setup POST. In the end of this setup, the node will be able to participate in the network and in the consensus protocol.

```
$ Welcome to Spacemesh. To get started you need a new local account. Create a new local user account now? (y/n) y
$ Generate account passphrase (y/n)? y
$ Add account info (enter text or ENTER):Avive main Spacemesh account
> Account successfully created. 
> Account public id: GZsJqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLanf 
> Account info: Avive Main Spacemesh account.
> Account balance: 0 Meshcoins.
> Account secret passphrase: @>n4E*bR]qG3sPq874s
> IMPORTANT!!! Please secure your passphrase in a password locker such as 1Password and write it down on a piece of paper and store it in a safe place. 
> Losing your password means permanent lost access to your account and the account coins.
> Account unlocked.
>
> Spacemesh requires a minimum of 300GB of free disk space. 250GB are used for POST and 50GB are reserved for the computer state. You may allocate additional disk space for POST in 300GB increments. 
$ POST allocation (GB): 300
> Checking disk...
> Check completed - 350GB free space available.
> The initial POST process may take up to 48 hours to complete. Once completed your copy of Spacemesh will join the network and you will start earning validation coin awards. Please don't exit this app until this one-time setup is complete.
> Working... [------XXXXXXXX] - 3% done
> POST Successfully created. Welcome to Spacemesh :-)
$
```



