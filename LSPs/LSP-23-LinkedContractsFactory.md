---
lip: 23
title: LSP23 Linked Contracts Factory
author: skimaharvey
discussions-to: <URL>
status: Draft
type: LSP
created: 2023-08-16
requires: ERC1167
---

## Table of Content

- [Simple Summary](#simple-summary)
- [Abstract](#abstract)
- [Motivation](#motivation)
- [Specification](#specification)
  - [Methods](#methods)
    - [deployContracts](#deploycontracts)
    - [deployERC1167Proxies](#deployerc1167proxies)
- [Implementation](#implementation)
- [Interface Cheat Sheet](#interface-cheat-sheet)
- [Copyright](#copyright)

**The official LSP23 Linked Contracts Factory address on LUKSO is: [0x2302222D55e2087a5e092E57e1D35Ed24C4123E3](https://explorer.lukso.network/address/0x2302222D55e2087a5e092E57e1D35Ed24C4123E3).**

To deploy this factory on other chains please see the [deployment section](#deployment).

## Simple Summary

Deploying smart contracts that need to interact with each other can be complicated. This is especially true when these contracts need to know each other's details at the time they are created. The LSP23 standard simplifies this process by providing a unified way to deploy such interdependent contracts. It also allows for additional actions to be taken automatically after the contracts are deployed, making the whole process more streamlined and less error-prone.

## Abstract

LSP23 simplifies the deployment of interdependent smart contracts by providing a standardized way to deploy and link contracts that require knowledge of each other's details at creation. It addresses the challenge of circular dependencies in contract deployment, enabling the establishment of complex contract systems with ease. Through the use of post-deployment modules, LSP 23 also facilitates additional actions after contracts are deployed, streamlining the process and reducing potential errors. This standard is particularly beneficial for deploying contract ecosystems where components need to interact closely, ensuring seamless integration and interaction across the deployed contracts.

The LSP23 Linked Contracts Factory standard introduces a unified interface for deploying interdependent smart contracts, also known as linked contracts. These contracts often require each other's addresses at the time of deployment, creating a circular dependency. LSP23 addresses this by allowing for the deployment of a primary contract and one or more secondary contracts, linking them together. The standard also supports the deployment of contracts as `ERC1167` minimal proxies and enables optional post-deployment modules for executing additional logic. This serves to simplify and standardize the deployment of complex contract systems.

## Motivation

While there are various methods for deploying smart contracts in the current ecosystem, the challenge of deploying interdependent contracts in a streamlined and secure manner remains. Custom solutions often exist, but they can be cumbersome and prone to errors. LSP23 aims to standardize this process, reducing the complexity and potential for mistakes. By generating the salt for contract deployment within the function from all deployment parameters, including the initialization calldata of the primary and secondary contracts and the post-deployment module calldata, the standard also ensures a fully decentralized deployment process. This guarantees consistent contract addresses across multiple chains, and an address can only be occupied by a deployment with exactly the same parameters. This prevents address squatting and enhances the overall security and integrity of the deployment process.

## Specification

### Methods

#### LSP23LinkedContractsFactory

The `LSP23LinkedContractsFactory` contract provides two main functions for deploying linked contracts: `deployContracts` and `deployERC1167Proxies`. Both functions allow the deployment of primary and secondary contracts, with optional post-deployment modules.

##### deployContracts

```solidity
function deployContracts(
    PrimaryContractDeployment calldata primaryContractDeployment,
    SecondaryContractDeployment calldata secondaryContractDeployment,
    address postDeploymentModule,
    bytes calldata postDeploymentModuleCalldata
)
    public
    payable
    returns (
        address primaryContractAddress,
        address secondaryContractAddress
    );
```

Deploys primary and secondary contracts and links them together. Optionally executes a post-deployment module.

_Parameters:_

- `primaryContractDeployment`: Deployment parameters for the primary contract.
- `secondaryContractDeployment`: Deployment parameters for the secondary contract.
- `postDeploymentModule`: Address of the post-deployment module to execute.
- `postDeploymentModuleCalldata`: Calldata for the post-deployment module.

_Returns:_ address, address , the addresses of the deployed primary and secondary contracts.

##### deployERC1167Proxies

```solidity
function deployERC1167Proxies(
    PrimaryContractDeploymentInit calldata primaryContractDeploymentInit,
    SecondaryContractDeploymentInit calldata secondaryContractDeploymentInit,
    address postDeploymentModule,
    bytes calldata postDeploymentModuleCalldata
)
    public
    payable
    returns (
        address primaryContractAddress,
        address secondaryContractAddress
    );
```

Deploys primary and secondary contracts as ERC1167 proxies and links them together. Optionally executes a post-deployment module.

_Parameters:_

- `primaryContractDeploymentInit`: Deployment parameters for the primary contract proxy.
- `secondaryContractDeploymentInit`: Deployment parameters for the secondary contract proxy.
- `postDeploymentModule`: Address of the post-deployment module to execute.
- `postDeploymentModuleCalldata`: Calldata for the post-deployment module.

_Returns_: address, address , the addresses of the deployed primary and secondary contract proxies.

The primary contract proxy MUST be deployed with `CREATE2` using the following salt, which commits to the deployment parameters (excluding `fundingAmount`), including the initialization calldata of the primary contract:

```solidity
bytes32 primaryContractProxySalt = keccak256(
    abi.encode(
        primaryContractDeploymentInit.salt,
        primaryContractDeploymentInit.initializationCalldata,
        secondaryContractDeploymentInit.implementationContract,
        secondaryContractDeploymentInit.initializationCalldata,
        secondaryContractDeploymentInit.addPrimaryContractAddress,
        secondaryContractDeploymentInit.extraInitializationParams,
        postDeploymentModule,
        postDeploymentModuleCalldata
    )
);
```

The secondary contract proxy MUST be deployed with `CREATE2` using the salt `keccak256(abi.encodePacked(primaryContractAddress))`.

`computeERC1167Addresses` MUST return the addresses computed with the same salts.

The `fundingAmount` fields of the primary and secondary contracts are intentionally not part of the salt (for both `deployContracts` and `deployERC1167Proxies`), so the same contracts can have the same addresses on chains with different or no funding. Deployers sending native value at creation SHOULD check that their own transaction succeeded and handle contracts that are already deployed (for example, by funding them with a normal transfer).

_Example:_ with the factory at `0x2302222D55e2087a5e092E57e1D35Ed24C4123E3` and these parameters:

- `primaryContractDeploymentInit`: salt `0x2300000000000000000000000000000000000000000000000000000000000000`, fundingAmount `1`, implementationContract `0x1111111111111111111111111111111111111111`, initializationCalldata `0xc4d66de80000000000000000000000003333333333333333333333333333333333333333`
- `secondaryContractDeploymentInit`: fundingAmount `2`, implementationContract `0x2222222222222222222222222222222222222222`, initializationCalldata `0xc4d66de8`, addPrimaryContractAddress `true`, extraInitializationParams `0x1234`
- `postDeploymentModule`: `0x4444444444444444444444444444444444444444`, `postDeploymentModuleCalldata`: `0xabcdef`

the primary contract proxy salt is `0x12bc3e0d766cdc00af48779676e8aad8403a6053dab33087d2199dcac41e57fc`, the primary contract proxy is deployed at `0x620dA8fDee6392646009667A33df59Ef7a65E124` and the secondary contract proxy at `0x7d7B4a7b49E9fb939a5ABBFcf9Ec92feAa52a2F3`.

#### PostDeploymentModule

Post-deployment modules are optionals and executed after the primary and secondary contracts are deployed. The `executePostDeployment` function is called with the addresses of the deployed primary and secondary contracts as well as the calldata for the post-deployment module.

```solidity
    function executePostDeployment(
        address primaryContract,
        address secondaryContract,
        bytes calldata calldataToPostDeploymentModule
    ) public;
```

Executes post-deployment logic.

_Parameters:_

- primaryContract: Address of the primary contract.
- secondaryContract: Address of the secondary contract.
- calldataToPostDeploymentModule: Calldata for the post-deployment module.

The standard does not define who is allowed to call `executePostDeployment`. Access control for this function is left to each post-deployment module implementation.

## Implementation

An implementation can be found in the [lukso-network/lsp-smart-contracts](https://github.com/lukso-network/lsp-smart-contracts/blob/main/packages/lsp23-contracts/contracts/LSP23LinkedContractsFactory-v2.sol) repository (`LSP23LinkedContractsFactoryV2`).

## Interface Cheat Sheet

### ILSP23LinkedContractsFactory

```solidity
interface ILSP23LinkedContractsFactory {
    /**
     * @dev Emitted when a primary and secondary contract are deployed.
     * @param primaryContract Address of the deployed primary contract.
     * @param secondaryContract Address of the deployed secondary contract.
     * @param primaryContractDeployment Parameters used for the primary contract deployment.
     * @param secondaryContractDeployment Parameters used for the secondary contract deployment.
     * @param postDeploymentModule Address of the post-deployment module.
     * @param postDeploymentModuleCalldata Calldata passed to the post-deployment module.
     */
    event DeployedContracts(
        address indexed primaryContract,
        address indexed secondaryContract,
        PrimaryContractDeployment primaryContractDeployment,
        SecondaryContractDeployment secondaryContractDeployment,
        address postDeploymentModule,
        bytes postDeploymentModuleCalldata
    );

    /**
     * @dev Emitted when proxies of a primary and secondary contract are deployed.
     * @param primaryContract Address of the deployed primary contract proxy.
     * @param secondaryContract Address of the deployed secondary contract proxy.
     * @param primaryContractDeploymentInit Parameters used for the primary contract proxy deployment.
     * @param secondaryContractDeploymentInit Parameters used for the secondary contract proxy deployment.
     * @param postDeploymentModule Address of the post-deployment module.
     * @param postDeploymentModuleCalldata Calldata passed to the post-deployment module.
     */
    event DeployedERC1167Proxies(
        address indexed primaryContract,
        address indexed secondaryContract,
        PrimaryContractDeploymentInit primaryContractDeploymentInit,
        SecondaryContractDeploymentInit secondaryContractDeploymentInit,
        address postDeploymentModule,
        bytes postDeploymentModuleCalldata
    );


    /**
     * @param salt A unique value used to ensure each created proxies are unique. (Can be used to deploy the contract at a desired address.)
     * @param fundingAmount The value to be sent with the deployment transaction.
     * @param creationBytecode The bytecode of the contract with the constructor params.
     */
    struct PrimaryContractDeployment {
        bytes32 salt;
        uint256 fundingAmount;
        bytes creationBytecode;
    }

    /**
     * @param fundingAmount The value to be sent with the deployment transaction.
     * @param creationBytecode The constructor + runtime bytecode (without the primary contract's address as param)
     * @param addPrimaryContractAddress If set to `true`, this will append the primary contract's address + the `extraConstructorParams` to the `creationBytecode`.
     * @param extraConstructorParams Params to be appended to the `creationBytecode` (after the primary contract address) if `addPrimaryContractAddress` is set to `true`.
     */
    struct SecondaryContractDeployment {
        uint256 fundingAmount;
        bytes creationBytecode;
        bool addPrimaryContractAddress;
        bytes extraConstructorParams;
    }

    /**
     * @param salt A unique value used to ensure each created proxies are unique. (Can be used to deploy the contract at a desired address.)
     * @param fundingAmount The value to be sent with the deployment transaction.
     * @param implementationContract The address of the contract that will be used as a base contract for the proxy.
     * @param initializationCalldata The calldata used to initialise the contract. (initialization should be similar to a constructor in a normal contract.)
     */
    struct PrimaryContractDeploymentInit {
        bytes32 salt;
        uint256 fundingAmount;
        address implementationContract;
        bytes initializationCalldata;
    }

    /**
     * @param fundingAmount The value to be sent with the deployment transaction.
     * @param implementationContract The address of the contract that will be used as a base contract for the proxy.
     * @param initializationCalldata The first part of the initialisation calldata, everything before the primary contract address.
     * @param addPrimaryContractAddress If set to `true`, this will append the primary contract's address + the `extraInitializationParams` to the `initializationCalldata`.
     * @param extraInitializationParams Params to be appended to the `initializationCalldata` (after the primary contract address) if `addPrimaryContractAddress` is set to `true`
     */
    struct SecondaryContractDeploymentInit {
        uint256 fundingAmount;
        address implementationContract;
        bytes initializationCalldata;
        bool addPrimaryContractAddress;
        bytes extraInitializationParams;
    }

    /**
     * @dev Deploys a primary and a secondary linked contract.
     * @notice Contracts deployed. Contract Address: `primaryContractAddress`. Primary Contract Address: `primaryContractAddress`
     *
     * @param primaryContractDeployment Contains the needed parameter to deploy a contract. (`salt`, `fundingAmount`, `creationBytecode`)
     * @param secondaryContractDeployment Contains the needed parameter to deploy the secondary contract. (`fundingAmount`, `creationBytecode`, `addPrimaryContractAddress`, `extraConstructorParams`)
     * @param postDeploymentModule The module to be executed after deployment
     * @param postDeploymentModuleCalldata The data to be passed to the post deployment module
     *
     * @return primaryContractAddress The address of the primary contract.
     * @return secondaryContractAddress The address of the secondary contract.
     */
    function deployContracts(
        PrimaryContractDeployment calldata primaryContractDeployment,
        SecondaryContractDeployment calldata secondaryContractDeployment,
        address postDeploymentModule,
        bytes calldata postDeploymentModuleCalldata
    )
        external
        payable
        returns (
            address primaryContractAddress,
            address secondaryContractAddress
        );

    /**
     * @dev Deploys proxies of a primary contract and a secondary linked contract
     * @notice Contract proxies deployed. Primary Proxy Address: `primaryContractAddress`. Secondary Contract Proxy Address: `secondaryContractAddress`
     *
     * @param primaryContractDeploymentInit Contains the needed parameters to deploy a proxy contract. (`salt`, `fundingAmount`, `implementationContract`, `initializationCalldata`)
     * @param secondaryContractDeploymentInit Contains the needed parameters to deploy the secondary proxy contract. (`fundingAmount`, `implementationContract`, `addPrimaryContractAddress`, `initializationCalldata`, `extraInitializationParams`)
     * @param postDeploymentModule The module to be executed after deployment.
     * @param postDeploymentModuleCalldata The data to be passed to the post deployment module.
     *
     * @return primaryContractAddress The address of the deployed primary contract proxy
     * @return secondaryContractAddress The address of the deployed secondary contract proxy
     */
    function deployERC1167Proxies(
        PrimaryContractDeploymentInit calldata primaryContractDeploymentInit,
        SecondaryContractDeploymentInit
            calldata secondaryContractDeploymentInit,
        address postDeploymentModule,
        bytes calldata postDeploymentModuleCalldata
    )
        external
        payable
        returns (
            address primaryContractAddress,
            address secondaryContractAddress
        );

    /**
     * @dev Computes the addresses of a primary contract and a secondary linked contract
     *
     * @param primaryContractDeployment Contains the needed parameter to deploy the primary contract. (`salt`, `fundingAmount`, `creationBytecode`)
     * @param secondaryContractDeployment Contains the needed parameter to deploy the secondary contract. (`fundingAmount`, `creationBytecode`, `addPrimaryContractAddress`, `extraConstructorParams`)
     * @param postDeploymentModule The module to be executed after deployment
     * @param postDeploymentModuleCalldata The data to be passed to the post deployment module
     *
     * @return primaryContractAddress The address of the deployed primary contract.
     * @return secondaryContractAddress The address of the deployed secondary contract.
     */
    function computeAddresses(
        PrimaryContractDeployment calldata primaryContractDeployment,
        SecondaryContractDeployment calldata secondaryContractDeployment,
        address postDeploymentModule,
        bytes calldata postDeploymentModuleCalldata
    )
        external
        view
        returns (
            address primaryContractAddress,
            address secondaryContractAddress
        );

    /**
     * @dev Computes the addresses of a primary and a secondary linked contracts proxies to be created
     *
     * @param primaryContractDeploymentInit Contains the needed parameters to deploy a primary proxy contract. (`salt`, `fundingAmount`, `implementationContract`, `initializationCalldata`)
     * @param secondaryContractDeploymentInit Contains the needed parameters to deploy the secondary proxy contract. (`fundingAmount`, `implementationContract`, `addPrimaryContractAddress`, `initializationCalldata`, `extraInitializationParams`)
     * @param postDeploymentModule The module to be executed after deployment.
     * @param postDeploymentModuleCalldata The data to be passed to the post deployment module.
     *
     * @return primaryContractAddress The address of the deployed primary contract proxy
     * @return secondaryContractAddress The address of the deployed secondary contract proxy
     */
    function computeERC1167Addresses(
        PrimaryContractDeploymentInit calldata primaryContractDeploymentInit,
        SecondaryContractDeploymentInit
            calldata secondaryContractDeploymentInit,
        address postDeploymentModule,
        bytes calldata postDeploymentModuleCalldata
    )
        external
        view
        returns (
            address primaryContractAddress,
            address secondaryContractAddress
        );
}
```

### IPostDeploymentModule

```solidity
interface IPostDeploymentModule {
    /**
     * @dev Executes post-deployment logic.
     * @param primaryContractAddress Address of the deployed primary contract or proxy.
     * @param secondaryContractAddress Address of the deployed secondary contract or proxy.
     * @param postDeploymentModuleCalldata Calldata for the post-deployment module.
     */
    function executePostDeployment(
        address primaryContractAddress,
        address secondaryContractAddress,
        bytes calldata postDeploymentModuleCalldata
    ) external;
}
```

## Deployment

The `LSP23LinkedContractsFactory` is deployed at [`0x2302222D55e2087a5e092E57e1D35Ed24C4123E3`](https://explorer.lukso.network/address/0x2302222D55e2087a5e092E57e1D35Ed24C4123E3) on LUKSO and other EVM networks using the [Nick Factory contract](https://github.com/Arachnid/deterministic-deployment-proxy/tree/master). The following explains how to deploy `LSP23LinkedContractsFactory` at the same address on other EVM networks.

### LSP23LinkedContractsFactory Deployment

After the [deployment of Nick Factory on the network](https://github.com/Arachnid/deterministic-deployment-proxy/tree/master) ([`0x4e59b44847b379578588920cA78FbF26c0B4956C`](https://explorer.lukso.network/address/0x4e59b44847b379578588920cA78FbF26c0B4956C)), the `LSP23LinkedContractsFactory` can be deployed at `0x2302222D55e2087a5e092E57e1D35Ed24C4123E3` using the salt: `0x00000000000000000000000000000000000000000000000000000000038e431c` with the following transaction data from any EOA to Nicks Factory address `0x4e59b44847b379578588920cA78FbF26c0B4956C` with 1,300,000 GAS:

```js
0x00000000000000000000000000000000000000000000000000000000038e431c608060405234801561001057600080fd5b5061126e806100206000396000f3fe60806040526004361061003f5760003560e01c80636a66a7531461004457806372b19d361461007b578063754b86b51461009b578063dd5940f3146100ae575b600080fd5b610057610052366004610c1a565b6100ce565b604080516001600160a01b0393841681529290911660208301520160405180910390f35b34801561008757600080fd5b50610057610096366004610c1a565b610204565b6100576100a9366004610cc3565b61028d565b3480156100ba57600080fd5b506100576100c9366004610cc3565b610324565b6000806100e086356020890135610d37565b34146100ff57604051632fd9ca9160e01b815260040160405180910390fd5b61010c878787878761047d565b9150610118868361056c565b9050806001600160a01b0316826001600160a01b03167fe20570ed9bda3b93eea277b4e5d975c8933fd5f85f2c824d0845ae96c55a54fe8989898989604051610165959493929190610df0565b60405180910390a36001600160a01b038516156101fa576040517f28c4d14e0000000000000000000000000000000000000000000000000000000081526001600160a01b038616906328c4d14e906101c7908590859089908990600401610efc565b600060405180830381600087803b1580156101e157600080fd5b505af11580156101f5573d6000803e3d6000fd5b505050505b9550959350505050565b6000806000610216888888888861071a565b905061023161022b60608a0160408b01610f33565b826107a4565b92506102806102466040890160208a01610f33565b6040516bffffffffffffffffffffffff19606087901b166020820152603401604051602081830303815290604052805190602001206107a4565b9150509550959350505050565b60008061029f86356020890135610d37565b34146102be57604051632fd9ca9160e01b815260040160405180910390fd5b6102cb8787878787610809565b91506102d78683610876565b9050806001600160a01b0316826001600160a01b03167f0e20ea3d6273aab49a7dabafc15cc94971c12dd63a07185ca810e497e4e87aa68989898989604051610165959493929190610f4e565b60008060006103368888888888610975565b90506103648161034960408b018b610fee565b604051610357929190611035565b60405180910390206109be565b9250606061037788820160408a01611045565b156103e4576103896020890189610fee565b604080516001600160a01b03881660208201520160408051601f198184030181529190526103ba60608c018c610fee565b6040516020016103ce959493929190611084565b6040516020818303038152906040529050610429565b6103f16020890189610fee565b8080601f0160208091040260200160405190810160405280939291908181526020018383808284376000920191909152509293505050505b6040516bffffffffffffffffffffffff19606086901b16602082015261046f906034016040516020818303038152906040528051906020012082805190602001206109be565b925050509550959350505050565b60008061048d878787878761071a565b90506104a86104a26060890160408a01610f33565b826109cb565b91506000806001600160a01b03841660208a01356104c960608c018c610fee565b6040516104d7929190611035565b60006040518083038185875af1925050503d8060008114610514576040519150601f19603f3d011682016040523d82523d6000602084013e610519565b606091505b50915091508161056057806040517f4364b6ee00000000000000000000000000000000000000000000000000000000815260040161055791906110b8565b60405180910390fd5b50505095945050505050565b60006105bb6105816040850160208601610f33565b6040516bffffffffffffffffffffffff19606086901b166020820152603401604051602081830303815290604052805190602001206109cb565b905060006105cc6040850185610fee565b8080601f016020809104026020016040519081016040528093929190818152602001838380828437600092019190915250929350610614925050506080850160608601611045565b1561067157604080516001600160a01b038516602082015282910160408051601f1981840301815291905261064c6080870187610fee565b60405160200161065f94939291906110eb565b60405160208183030381529060405290505b600080836001600160a01b03168660000135846040516106919190611127565b60006040518083038185875af1925050503d80600081146106ce576040519150601f19603f3d011682016040523d82523d6000602084013e6106d3565b606091505b50915091508161071157806040517f9654a85400000000000000000000000000000000000000000000000000000000815260040161055791906110b8565b50505092915050565b6000853561072b6060880188610fee565b61073b6040890160208a01610f33565b61074860408a018a610fee565b61075860808c0160608d01611045565b61076560808d018d610fee565b8c8c8c6040516020016107839c9b9a99989796959493929190611143565b60405160208183030381529060405280519060200120905095945050505050565b6040513060388201526f5af43d82803e903d91602b57fd5bf3ff602482015260148101839052733d602d80600a3d3981f3363d3d373d3d3d363d738152605881018290526037600c820120607882015260556043909101206000905b90505b92915050565b6000806108198787878787610975565b905061086b60208801358261083160408b018b610fee565b8080601f016020809104026020016040519081016040528093929190818152602001838380828437600092019190915250610a6892505050565b979650505050505050565b6000806108866020850185610fee565b8080601f0160208091040260200160405190810160405280939291908181526020018383808284376000920191909152509293506108ce925050506060850160408601611045565b1561092b57604080516001600160a01b038516602082015282910160408051601f198184030181529190526109066060870187610fee565b60405160200161091994939291906110eb565b60405160208183030381529060405290505b6040516bffffffffffffffffffffffff19606085901b16602082015261096d908535906034016040516020818303038152906040528051906020012083610a68565b949350505050565b600085356109866020870187610fee565b6109966060890160408a01611045565b6109a360608a018a610fee565b898989604051602001610783999897969594939291906111cf565b6000610800838330610b73565b6000763d602d80600a3d3981f3363d3d373d3d3d363d730000008360601b60e81c176000526e5af43d82803e903d91602b57fd5bf38360781b1760205281603760096000f590506001600160a01b0381166108035760405162461bcd60e51b815260206004820152601760248201527f455243313136373a2063726561746532206661696c65640000000000000000006044820152606401610557565b600083471015610aba5760405162461bcd60e51b815260206004820152601d60248201527f437265617465323a20696e73756666696369656e742062616c616e63650000006044820152606401610557565b8151600003610b0b5760405162461bcd60e51b815260206004820181905260248201527f437265617465323a2062797465636f6465206c656e677468206973207a65726f6044820152606401610557565b8282516020840186f590506001600160a01b038116610b6c5760405162461bcd60e51b815260206004820152601960248201527f437265617465323a204661696c6564206f6e206465706c6f79000000000000006044820152606401610557565b9392505050565b6000604051836040820152846020820152828152600b8101905060ff815360559020949350505050565b600060808284031215610baf57600080fd5b50919050565b80356001600160a01b0381168114610bcc57600080fd5b919050565b60008083601f840112610be357600080fd5b50813567ffffffffffffffff811115610bfb57600080fd5b602083019150836020828501011115610c1357600080fd5b9250929050565b600080600080600060808688031215610c3257600080fd5b853567ffffffffffffffff80821115610c4a57600080fd5b610c5689838a01610b9d565b96506020880135915080821115610c6c57600080fd5b9087019060a0828a031215610c8057600080fd5b819550610c8f60408901610bb5565b94506060880135915080821115610ca557600080fd5b50610cb288828901610bd1565b969995985093965092949392505050565b600080600080600060808688031215610cdb57600080fd5b853567ffffffffffffffff80821115610cf357600080fd5b908701906060828a031215610d0757600080fd5b90955060208701359080821115610d1d57600080fd5b610d2989838a01610b9d565b9550610c8f60408901610bb5565b80820180821115610803577f4e487b7100000000000000000000000000000000000000000000000000000000600052601160045260246000fd5b6000808335601e19843603018112610d8857600080fd5b830160208101925035905067ffffffffffffffff811115610da857600080fd5b803603821315610c1357600080fd5b81835281816020850137506000828201602090810191909152601f909101601f19169091010190565b80358015158114610bcc57600080fd5b6080815285356080820152602086013560a08201526000610e1360408801610bb5565b6001600160a01b0380821660c0850152610e3060608a018a610d71565b9250608060e0860152610e4861010086018483610db7565b92505083820360208501528735825280610e6460208a01610bb5565b16602083015250610e786040880188610d71565b60a06040840152610e8d60a084018284610db7565b915050610e9c60608901610de0565b15156060830152610eb06080890189610d71565b8383036080850152610ec3838284610db7565b9350505050610edd60408401876001600160a01b03169052565b8281036060840152610ef0818587610db7565b98975050505050505050565b60006001600160a01b03808716835280861660208401525060606040830152610f29606083018486610db7565b9695505050505050565b600060208284031215610f4557600080fd5b61080082610bb5565b6080815285356080820152602086013560a08201526000610f726040880188610d71565b606060c0850152610f8760e085018284610db7565b915050828103602084015286358152610fa36020880188610d71565b60806020840152610fb8608084018284610db7565b915050610fc760408901610de0565b15156040830152610fdb6060890189610d71565b8383036060850152610ec3838284610db7565b6000808335601e1984360301811261100557600080fd5b83018035915067ffffffffffffffff82111561102057600080fd5b602001915036819003821315610c1357600080fd5b8183823760009101908152919050565b60006020828403121561105757600080fd5b61080082610de0565b60005b8381101561107b578181015183820152602001611063565b50506000910152565b8486823760008582016000815285516110a1818360208a01611060565b018385823760009301928352509095945050505050565b60208152600082518060208401526110d7816040850160208701611060565b601f01601f19169190910160400192915050565b600085516110fd818460208a01611060565b855190830190611111818360208a01611060565b0183858237600093019283525090949350505050565b60008251611139818460208701611060565b9190910192915050565b8c81526101006020820152600061115f61010083018d8f610db7565b6001600160a01b03808d1660408501528382036060850152611182828c8e610db7565b9150891515608085015283820360a085015261119f82898b610db7565b90871660c085015283810360e085015290506111bc818587610db7565b9f9e505050505050505050505050505050565b89815260c0602082015260006111e960c083018a8c610db7565b8815156040840152828103606084015261120481888a610db7565b90506001600160a01b038616608084015282810360a0840152611228818587610db7565b9c9b50505050505050505050505056fea264697066735822122040b265a2cc07522abf351de646146eb357105c0ac0ef6a09f37ac3bee05609df64736f6c63430008110033;
```

This should deploy the `LSP23LinkedContractsFactory` at the following address: `0x2302222D55e2087a5e092E57e1D35Ed24C4123E3`.

The deployed [implementation code can be found here](https://github.com/lukso-network/lsp-smart-contracts/blob/main/packages/lsp23-contracts/contracts/LSP23LinkedContractsFactory-v2.sol). Step-by-step instructions are in the [LSP23 package README](https://github.com/lukso-network/lsp-smart-contracts/blob/main/packages/lsp23-contracts/README.md#deploy-the-factory-on-a-new-chain).

- The source code is generated with `0.8.17` compiler version, `london` EVM version and with `1000` optimization runs. The Standard JSON input is [`Standard-JSON-input-LSP23LinkedContractsFactoryV2.json`](https://github.com/lukso-network/lsp-smart-contracts/blob/main/deployments/std-json-inputs/Standard-JSON-input-LSP23LinkedContractsFactoryV2.json).

## Copyright

Copyright and related rights waived via CC0.
