## Overview

There are two kinds of data feeds:

1. Data feeds that take their source data from an _off-chain_ source and 
2. Data feeds that take their source data from an _on-chain_ source.

## Preliminary Discussion

There are two common approaches for data feeds, _delivery on request_ and _continuous delivery_.

### Delivery on request

Delivery on request is the approach whereby a data feed smart-contract user makes a call to the data feed _smart-contract_ to request the delivery of data. 

The data feed smart-contract _operator_ then gets the data (e.g. from Kraken) and insert the data into the data feed smart-contract.

The data feed smart-contract then delivers the data to the data feed user.

Advantage of this approach are
- Fast delivery of data

Disadvantages are
- Visibility of the data _request_ before the data has been delivered.
- Uncertainty over delivered data
- Does not scale well in terms of gas usage for many data feed smart-contract users

### Continuous delivery

The second common practice for data feeds is continous delivery. Continuous delivery
is the approach whereby the data feed smart contract operator continously delivers 
data to the data feed smart contract. 

To request data, a data feed smart-contract user just _reads_ from the data-feed smart-contract.

Advantage of this approach are
- No visibility of the data _request_ before the data has been delivered.
- Certainty over delivered data
- Scales well in terms of gas usage for many data feed smart-contract users

Disadvantages are
- Potential for delayed data
- Visibility of the data as stored in the contract before request that acts upon this data has been made

### Hybrid approach

The Melonport solution for a data feed module is mostly derived from the continous delivery approach.

By using a self imposed frequency _f_ for how often the data feed smart-contract should be updated with new data and by using a _expiration time_ for the how long data is considered valid. One can set an upper limit for how long data can be delayed between the continuous calls.

Advantage of this approach are
- No visibility of the data _request_ before the data has been delivered.
- Certainty over delivered data
- Scales well in terms of gas usage for many data feed smart-contract users
- Mitigated potential for delayed data

Disadvantages are
- Visibility of the data as stored in the contract before request that acts upon this data has been made

### Malicious or Inactive Data Feed

Should a data feed smart-contract operator become malicious or inactive, i.e. deliver wrong or infrequent data or stop delivering data at all to the data feed contract all investors of any given portfolio can still redeem the portion they own of all assets a portfolio holds _independently_ of an active data feed.

## Technical Overview

### General Implemenations

All data feed smart-contracts should have two fields called _frequency_ and _validity_.

The corresponding function signatures in Solidity are

- `function getFrequency() constant returns (uint) { return frequency; }`
- `function getValidity() constant returns (uint) { return validity; }`

### Price Feeds

Price Feeds are a subset of Data Feeds.

- A data field
```
    struct Data {
        uint timestamp; // Timestamp of last price update of this asset
        uint price; // Price of asset quoted against `quoteAsset` times ten to the power of {decimals of this asset}
    }
    mapping (address => Data) data; // Address of asset => price of asset
``` 

- A quote asset
```
    /// Note: By definition the price of the quote asset against itself (quote asset) is always equals one
    address quoteAsset; // Is the quote asset of a portfolio against which all other assets are priced against
```
**Important:** The quote asset has to be the same as the `referenceAsset`in the [Core] contract. 

The corresponding function signatures in Solidity are
```
    // Pre: Asset has been initialised
    // Post: Returns boolean if data is valid
    function getStatus(address ofAsset)
        constant
        data_initialised(ofAsset)
        returns (bool)
    {
        return now - data[ofAsset].timestamp <= validity;
    }

    // Pre: Asset has been initialised and is active
    // Post: Price of asset, where last updated not longer than `validity` seconds ago
    function getPrice(address ofAsset)
        constant
        data_initialised(ofAsset)
        data_still_valid(ofAsset)
        returns (uint)
    {
        return data[ofAsset].price;
    }

    // Pre: Asset has been initialised and is active
    // Post: Timestamp and price of asset, where last updated not longer than `validity` seconds ago
    function getData(address ofAsset)
        constant
        data_initialised(ofAsset)
        data_still_valid(ofAsset)
        returns (uint, uint)
    {
        return (data[ofAsset].timestamp, data[ofAsset].price);
    }
```

and 

```
    function getQuoteAsset() constant returns (address) { return quoteAsset; }
```
