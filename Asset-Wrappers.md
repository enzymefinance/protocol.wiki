## Overview

Asset/Wrappers describes how Assets should be built to be compliant with the Melon Protocol but also with the Melon Portal (Interface).

**Important** Asset/Wrappers are not a Melon module class that pays rewards in Melon token to its developers, as in general they are not specifically developed for Melon. Even if there needs to be a wrapper built, it can be assumed that there is at least one group or party incentivized to do so. For example the Asset Creator.

## Technical Overview

- `name`
- `symbol`
- `decimals`
- all functions and fields from [ERC20 Token contract](https://github.com/ethereum/EIPs/issues/20) standard

If asset requires active action of the user for example in the form of voting then this has to be coded into a asset `wrapper`. That is an extension of the original asset contract that allows outside parties - in particular the Portfolio Manger - to retain _actions_ or _rights_ and avoid penalization from non-action.

In above case the asset _wrapper_ of the underlying asset would be used.

## Assets/Wrappers Address List

List of Addresses as deployed on the various Ethereum networks.

### Currently used Asset Address List on Kovan

- EtherToken [0x7506c7BfED179254265d443856eF9bda19221cD7](https://kovan.etherscan.io/address/0x7506c7bfed179254265d443856ef9bda19221cd7)
- MelonToken [0x4dffea52b0b4b48c71385ae25de41ce6ad0dd5a7](https://kovan.etherscan.io/address/0x4dffea52b0b4b48c71385ae25de41ce6ad0dd5a7)
- BitcoinToken [0x9E4C56a633DD64a2662bdfA69dE4FDE33Ce01bdd](https://kovan.etherscan.io/address/0x9e4c56a633dd64a2662bdfa69de4fde33ce01bdd)
- RepToken [0xC151b622fDeD233111155Ec273BFAf2882f13703](https://kovan.etherscan.io/address/0xc151b622fded233111155ec273bfaf2882f13703)
- EuroToken [0xF61b8003637E5D5dbB9ca8d799AB54E5082CbdBc](https://kovan.etherscan.io/address/0xf61b8003637e5d5dbb9ca8d799ab54e5082cbdbc)

### Intended Extension

#### Acknowledgements
[Maker](https://makerdao.com/) for their work on the [asset address list](https://github.com/OasisDEX/oasis-pro/blob/ce7011369bb25826e42cd907d37f988cf81f7b21/frontend/packages/dapple/package-post-init.js#L45-L108).

```
const tokens = {
  ropsten: {
    'W-ETH': '0xece9fa304cc965b00afc186f5d0281a00d3dbbfd',
    DAI: '0x0000000000000000000000000000000000000000',
    MKR: '0xa7f6c9a5052a08a14ff0e3349094b6efbc591ea4',
    DGD: '0x1ab3bd2e2670d6e00ca406217e4d327f7f946d7e',
    GNT: '0x7fb3c4ff78bd0305a6ec436eda79303f981c5938',
    'W-GNT': '0xa5d92f318247c3b43241436dbb55ec4be600dc42',
    REP: '0xf75caa57375a75dfc1a7ea917d6abb2c95511053',
    ICN: '0x5b73d26807ea72287bafa1a27fccf8ece5deabc4',
    '1ST': '0xa8c784efdfe7d48bc5df28f770b6454a037e2abe',
    SNGLS: '0xf48cf5ad04afa369fe1ae599a8f3699c712b0352',
    VSL: '0x5017f42cf680fcbcab1093263468745c9af63e35',
    PLU: '0xcfe185ce294b443c16dd89f00527d8b25c45bf9d',
    MLN: '0xd4a8f8293d639752e263be3869057eaf7536e005',
  },
  morden: {
    'W-ETH': '0x52fe88b987c7829e5d5a61c98f67c9c14e6a7a90',
    DAI: '0xa6581e37bb19afddd5c11f1d4e5fb16b359eb9fc',
    MKR: '0xffb1c99b389ba527a9194b1606b3565a07da3eef',
    DGD: '0x3c6f5633b30aa3817fa50b17e5bd30fb49bddd95',
    GNT: '0x0000000000000000000000000000000000000000',
    'W-GNT': '0x0000000000000000000000000000000000000000',
    REP: '0x0000000000000000000000000000000000000000',
    ICN: '0x0000000000000000000000000000000000000000',
    '1ST': '0x0000000000000000000000000000000000000000',
    SNGLS: '0x0000000000000000000000000000000000000000',
    VSL: '0x0000000000000000000000000000000000000000',
    PLU: '0x0000000000000000000000000000000000000000',
    MLN: '0x0000000000000000000000000000000000000000',
  },
  live: {
    'W-ETH': '0xecf8f87f810ecf450940c9f60066b4a7a501d6a7',
    DAI: '0x0000000000000000000000000000000000000000',
    MKR: '0xc66ea802717bfb9833400264dd12c2bceaa34a6d',
    DGD: '0xe0b7927c4af23765cb51314a0e0521a9645f0e2a',
    GNT: '0xa74476443119a942de498590fe1f2454d7d4ac0d',
    'W-GNT': '0x01afc37f4f85babc47c0e2d0eababc7fb49793c8',
    REP: '0x48c80f1f4d53d5951e5d5438b54cba84f29f32a5',
    ICN: '0x888666ca69e0f178ded6d75b5726cee99a87d698',
    '1ST': '0xaf30d2a7e90d7dc361c8c4585e9bb7d2f6f15bc7',
    SNGLS: '0xaec2e87e0a235266d9c5adc9deb4b2e29b54d009',
    VSL: '0x5c543e7ae0a1104f78406c340e9c64fd9fce5170',
    PLU: '0xd8912c10681d8b21fd3742244f44658dba12264e',
    MLN: '0xbeb9ef514a379b997e0798fdcc901ee474b6d9a1',
  },
};

// http://numeraljs.com/ for formats
const tokenSpecs = {
  'W-ETH': { precision: 18, format: '0,0.00[0000000000000000]' },
  DAI: { precision: 18, format: '0,0.00[0000000000000000]' },
  MKR: { precision: 18, format: '0,0.00[0000000000000000]' },
  DGD: { precision: 9, format: '0,0.00[0000000]' },
  GNT: { precision: 18, format: '0,0.00[0000000000000000]' },
  'W-GNT': { precision: 18, format: '0,0.00[0000000000000000]' },
  REP: { precision: 18, format: '0,0.00[0000000000000000]' },
  ICN: { precision: 18, format: '0,0.00[0000000000000000]' },
  '1ST': { precision: 18, format: '0,0.00[0000000000000000]' },
  SNGLS: { precision: 0, format: '0,0' },
  VSL: { precision: 18, format: '0,0.00[0000000000000000]' },
  PLU: { precision: 18, format: '0,0.00[0000000000000000]' },
  MLN: { precision: 18, format: '0,0.00[0000000000000000]' },
};
```