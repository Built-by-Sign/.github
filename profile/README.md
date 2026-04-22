<p align="center">
  <img src="banner.png" alt="Sign" width="320" />
</p>

## Welcome to Built by Sign

This is the open-source home for **[Sign](https://sign.global)**, the team building **Sovereign Infrastructures for Global Nations**. We treat attestations as operational infrastructure: portable cryptographic evidence for money systems (CBDC and stablecoins), identity systems (verifiable credentials), and capital distribution (grants, benefits, allocations).

You'll find two kinds of work here: **Sign-original projects** we've open-sourced for the community, and **customized forks** of upstream projects (e.g. Hyperledger) that we maintain for our own deployments.

## Sovereign Ledger: Fabric-X

[Fabric-X](https://github.com/hyperledger/fabric-x) is Hyperledger's re-architecture of Hyperledger Fabric, introducing a decomposed microservice peer and the Arma sharded BFT ordering service to push throughput past 200k TPS. We customize and extend it here to power Sign's CBDC and sovereign-scale ledger deployments.

- [fabric-x](https://github.com/Built-by-Sign/fabric-x): our fork of `hyperledger/fabric-x`, the high-throughput rearchitecture of Hyperledger Fabric.
- [fabric-x-committer](https://github.com/Built-by-Sign/fabric-x-committer): our fork of `hyperledger/fabric-x-committer`, the post-ordering validation and commit pipeline.
- [fabric-token-sdk](https://github.com/Built-by-Sign/fabric-token-sdk): our fork of `hyperledger-labs/fabric-token-sdk`, APIs and services for token-based distributed applications.
- [fabric-smart-client](https://github.com/Built-by-Sign/fabric-smart-client): our fork of `hyperledger-labs/fabric-smart-client`, a framework for building Fabric(x)-based applications.
- [fabric-x-network](https://github.com/Built-by-Sign/fabric-x-network): one-command deployment of multi-organization Fabric-X networks with automated certificate management and Docker-native orchestration.
- [fabric-x-tool](https://github.com/Built-by-Sign/fabric-x-tool): operational tooling for Fabric-X.
- [swift](https://github.com/Built-by-Sign/swift): Go library for reading, writing, and manipulating SWIFT MT (FIN) messages.

## EVM Tooling

- [foundry-deployer](https://github.com/Built-by-Sign/foundry-deployer): deterministic CREATE3 deployments for Foundry, with version management, JSON tracking, and GitHub Actions integration.
- [foundry-deployer-template](https://github.com/Built-by-Sign/foundry-deployer-template): minimal starter template wired up with `foundry-deployer`.
- [layerzero-oft-safe-manager](https://github.com/Built-by-Sign/layerzero-oft-safe-manager): single-page UI for reading, diffing, and proposing LayerZero V2 OFT config changes as Gnosis Safe multisig transactions.
- [hyperliquid-spot-deployment-ui](https://github.com/Built-by-Sign/hyperliquid-spot-deployment-ui): browser tool for deploying any ERC-20 token on Hyperliquid spot.
- [ethsign-v4-evm](https://github.com/Built-by-Sign/ethsign-v4-evm): Solidity contracts for multi-party document signing with sequential step enforcement and EIP-712 typed signatures.

## Solana Reference Patterns

Small, focused Anchor programs published as building blocks and teaching examples.

- [access-control-solana](https://github.com/Built-by-Sign/access-control-solana): hierarchical access control, two-step ownership transfers, and secure permission management.
- [signature-verification-solana](https://github.com/Built-by-Sign/signature-verification-solana): ed25519 and secp256k1 signature verification via the instructions sysvar.
- [event-pattern-solana](https://github.com/Built-by-Sign/event-pattern-solana): event-driven instruction pattern.
- [hook-cpi-pattern-solana](https://github.com/Built-by-Sign/hook-cpi-pattern-solana): caller program that stores a hook program address and invokes it via CPI.

## Utilities

- [keychain-extension](https://github.com/Built-by-Sign/keychain-extension): Chrome extension that stores and protects login credentials using your MetaMask wallet.

## Contributing

Issues and pull requests are welcome on any public repo in this organization.

For our Hyperledger forks, please also check whether your change belongs upstream; we try to contribute back where possible.

## Security

To report a vulnerability, please email [security@sign.global](mailto:security@sign.global).

## License

Every repository is licensed independently. Most projects in this organization are released under **Apache-2.0**; check the `LICENSE` file in the repo you're interested in for the authoritative terms.
