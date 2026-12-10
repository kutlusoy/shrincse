# shrincse

Research prototype for evaluating stateless hash-based signatures for Elektron Net DOA-PQ.

## 1. Upstream reference

The [upstream submodule](upstream/shrincs-golf) pins the Yukon-accepted SHRINCS+ submission `5f53475c-5ff0-4181-99df-aa618ae4b3ff`. Its claim specifies a 2,802-byte signature and a verification bound of 560,400 model cycles. The bound is defined by the competition contract.

```sh
git submodule update --init
```

See the [submission claim](https://github.com/Layr-Labs/shrincs.golf/blob/20fc24ae01a677c8f79cc59f50b3f8d341f3978e/submission/claim.json) and the [pinned verification instructions](https://github.com/Layr-Labs/shrincs.golf/blob/20fc24ae01a677c8f79cc59f50b3f8d341f3978e/README.md).

## 2. Validation scope

- Reproduce the pinned submission before using it as a reference for a native port.
- Verify deterministic recovery from an existing seed or BIP32 master extended private key without persisted signing state or an additional backup.
- Verify SEC and Iron Gate integration.
- Measure key generation, signing, verification, and key and signature sizes on Android ARM64. Compare against SLH-DSA-SHA2-128s under the same conditions.

The upstream verification suite, native port, integration, and benchmarks are pending.
