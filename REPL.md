## Overview
The REPL is an interactive API enabling local users to execute various commands, execute transactions and get accounts and balances data. The REPL uses OS Services to execute commands and get back state data. Some commands are one-step commands, for example, get account coin balance and some may involve multiple interactive steps, for example, setup a POST commitment.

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
$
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

### Setup POST

### Transfer coins between 2 accounts

### Modify any CLI flag or param

### Restart Node
