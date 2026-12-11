---
lip: 15
title: Transaction Relay Service API
author: Hugo Masclet <git@hugom.xyz>, Callum Grindle <callumgrindle@gmail.com>
discussions-to: https://discord.gg/E2rJPP4
status: Draft
type: LSP
created: 2022-10-05
---

## Simple Summary

A Transaction Relay Service API for consistency across all Transaction Relay Service providers.

## Abstract

LSP15 standardizes the interface for Transaction Relay Services (TRS), facilitating the seamless execution of transactions on behalf of users, and covering their gas costs. This initiative ensures consistency across TRS providers, making applications universally compatible, irrespective of the relay service chosen. This standard is pivotal for fostering an open marketplace where users can select a TRS that best suits their needs, enhancing user experience and accessibility within the LUKSO ecosystem. By specifying a clear API for transaction execution and quota management, LSP15 simplifies the integration process for developers, encouraging broader adoption of TRS. This standard embodies the vision of a more inclusive blockchain environment, where technical barriers are minimized, allowing for greater participation and innovation.

The [LSP-6-KeyManager](./LSP-6-KeyManager.md) proposes an [`executeRelayCall()`](./LSP-6-KeyManager.md#executerelaycall) function. It allows anybody to execute `_calldata` payload on a set ERC725 X or Y smart contract, given they have a signed message from a valid executor. This opens the way to Transaction Relay Services which send transactions on behalf of a user to cover their gas costs.

This document describes the API for a Transaction Relay Service.

## Motivation

Standardizing the Transaction Relay Service API enables applications to be compatible with all Transaction Relay Services which may be built, and avoids a situation where specific applications are only compatible with specific Transaction Relay Services. This is essential for an open marketplace of Transaction Relay Services where a user can select the service which best fits their needs.

## Specification

### API

#### POST `/execute`

Executes a signed transaction on behalf of a Universal Profile using `executeRelayCall`.

- `address` - The address of the Universal Profile which is executing the transaction.
- `transaction` - An object containing the transaction parameters which will be executed with `executeRelayCall`.
  - `abi` - The abi-encoded transaction data (_e.g: a function call on the Universal Profile smart contract_) which will be passed as the payload parameter to the `executeRelayCall` function.
  - `signature` - The signed message according to LSP6 specification.
  - `nonce` - The nonce of the KeyManager fetched by calling `getNonce(address address, uint128 channelId)` on the LSP6 KeyManager contract.
  - `validityTimestamps` (optional) - Two concatenated `uint128` timestamps which indicate a time duration for which the transaction will be considered valid. If no validityTimestamps parameter is passed the relayer should assume that validityTimestamps is `0` and the transaction will be valid indefinitely until it is executed.
  - `domain` (optional domain for future dapp or custom funding)
  - `chainId` chainId for the transaction (readable without an abi decode of the LSP25 data)

##### Request body

```json
{
  "address": "0xBB645D97B0c7D101ca0d73131e521fe89B463BFD", // Address of the UP
  "transaction": {
    "abi": "0x7f23690c5ef83ad9559033e6e941db7d7c495acdce616347d28e90c7ce47cbfcfcad3bc5000000000000000000000000000000000000000000000000000000000000004000000000000000000000000000000000000000000000000000000000000000596f357c6aa5a21984a83b7eef4cb0720ac1fcf5a45e9d84c653d97b71bbe89b7a728c386a697066733a2f2f516d624b43744b4d7573376741524470617744687a32506a4e36616f64346b69794e436851726d3451437858454b00000000000000",
    "signature": "0x43c958b1729586749169599d7e776f18afc6223c7da21107161477d291d497973b4fc50a724b1b2ab98f3f8cf1d5cdbbbdf3512e4fbfbdc39732229a15beb14a1b",
    "nonce": 1, // KeyManager nonce
    "validityTimestamps": "0x0000000000000000000000006420f3f000000000000000000000000065ec82d0"
  },
  "chainId": 42, // chain Id readable outside of LSP25 for the relayer (this is what goes into the logs for example)
  "domain": "DAPPDOMAIN", // For future custom or dapp funding.
}
```

##### Response

```json
{
  "transactionHash": "0xBB645D97B0c7D101ca0d73131e521fe89B463BFD"
}
```

#### POST `/quota`

Returns the available quota left for a registered Universal Profile.

- `signature` - The result of signing a hash calculated as an EIP-712 hash where the message is
  - keccak256(`address`, `timestamp`) without chainId or domain
  - keccak255(`address`, `timestamp`, `chainId`, `domain` || '')
- `address` - The controller address with permissions on the Universal Profile used to create the signature value.
- `timestamp` - Represents the time the signature was created. Must be +/- 300 seconds from current time to be considered a valid request. Value should be `int`, `int256`, `uint` or `uint256`.

##### Request body

```json
{
  "address": "0xBB645D97B0c7D101ca0d73131e521fe89B463BFD",
  "timestamp": 1656408193,
  "signature": "0xf480c87a352d42e49112257cc6afab0ff8365bb769424bb42e79e78cd11debf24fd5665b03407d8c2ce994cf5d718031a51a657d4308f146740e17e15b9747ef1b"
  "chainId": 42, // Optional in relayer v1, required in relayer v2
  "domain": "DAPPDOMAIN", // Optional dapp domain for future extendability of custom or dapp funding.
}
```

##### Response

```json
{
  "quota": 1543091, // You have YYY left (includes custom or dapp funding)
  "unit": "gas", // could be "lyx", "transactionCount"
  "totalQuota": 5000000, // total gas for the month
  "resetDate": 1656408193, // reset data is always the same across all chains.
  "networks": { // future relayer v2 cross chain quote
    "42": {
      "quota": 1543091, // You have YYY left (includes custom or dapp funding if enabled)
      "unit": "gas", // could be "lyx", "transactionCount"
      "totalQuota": 5000000, // total gas for the month (user quota only, no dapp funding)
    },
    ...
  }
}
```

- `quota` shows available balance left in units defined by `unit`
- `unit` could be `gas`, `lyx` or `transactionCount` depending on the business model
- `totalQuota` reflects total limit. i.e. available + used quota since reset
- `resetDate` gives date that available quota will reset, e.g. a monthly allowance

> Quota systems could also use a Pay As You Go model, in which case totalQuota and resetData can be omitted

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
