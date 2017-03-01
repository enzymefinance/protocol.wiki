## Overview

Asset/Wrappers describes how Assets should be built to be compliant with the Melon Protocol but also the Melon Portal (Interface).

**Important** Asset/Wrappers are not a Melon module class that pays rewards in Melon token to its developers, as in general they are not specifically developed for Melon. Even if there needs to be a wrapper built, it can be assumed that there is at least one group or party incentivized to do so. For example the Asset Creator.

## Technical Overview

- `name`
- `symbol`
- `decimals`
- all functions and fields from [ERC20 Token contract](https://github.com/ethereum/EIPs/issues/20) standard

If asset requires active action of the user for example in the form of voting then this has to be coded into a asset `wrapper`. That is an extension of the original asset contract that allows outside parties - in particular the Portfolio Manger - to retain _actions_ or _rights_ and avoid penalisation from non-action.

If above case the asset wrapper would be used instead of the original asset.

## Assets Deployed on Ropsten
- Ether Token: 0x632a40acd4975295495f45190e612ef15c84ae91
- Bitcoin Token: 0xCb8d1b21f0CEB07959E47Eb8152F25332939c0dC
- Rep Token: 0x9265C634b43BaFc5305fed65c157eE1d7B6B8B50
- Euro Token: 0x6d7E5Ec3d87Cbe5d6efa611f86ea27DA53C9a360