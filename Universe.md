## Overview 

- Pre-defines a set of assets the Portfolio Manager can trade in. Portfolio manager only be able to trade those assets.
- Pre-defines a set of price feeds linked to those assets against which performance is calculated.
- Links a [[Risk Management]] module to the Universe module which
    - Links Asset Pairs to Exchange(s). The Portfolio Manager can only trades these asset pairs at the linked against exchanges. In the quantity and time horizon specified in the Risk management module itself.

From the view point of the portfolio manager the assets, price feed and risk managment module(s) defined in the Universe module makes up the _universe_ in which he/she can act.

The portfolio manager can not act outside of this predefined universe, or in the words of Carl Sagan
> The universe is not required to be in perfect harmony with human ambition.

