# Experiment 7: AI-Powered Smart Contract for Decentralized Negotiation

## Name: THANGAADHAVAN S

## Reg.no: 212225240168

## Aim

To create a smart contract that integrates AI logic for automated negotiation in decentralized commerce. The contract adjusts prices dynamically based on predefined pricing algorithms and negotiation ranges using Solidity.

## Algorithm

### Step 1: AI-Powered Dynamic Pricing

1. The seller lists an item with a minimum price, maximum price, and base price.
2. The buyer submits an offer price.
3. The smart contract evaluates the offer using Solidity-based dynamic pricing logic.
4. The pricing algorithm considers the base price, minimum price, maximum price, and buyer's offer.

### Step 2: Smart Contract Counteroffer

1. The contract automatically generates a counteroffer if the buyer's offer is below the acceptable price.
2. If the buyer's offer meets the calculated price, the transaction is executed on-chain.
3. If the offer is too low, the buyer receives a refund and the counteroffer is displayed.

### Step 3: Settlement and Price Learning

1. Completed transactions are recorded on the blockchain.
2. Transaction events provide a record of completed sales.
3. The pricing mechanism can be extended to incorporate historical transaction data and AI-based learning.

## Program

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract AIPoweredNegotiation {
    struct Item {
        address seller;
        uint256 minPrice;
        uint256 maxPrice;
        uint256 basePrice;
        bool sold;
    }

    mapping(uint256 => Item) public items;
    uint256 public itemCount;

    event ItemListed(uint256 itemId, uint256 basePrice);
    event OfferMade(uint256 itemId, address buyer, uint256 offer);
    event CounterOffer(uint256 itemId, uint256 counterOffer);
    event Sold(uint256 itemId, address buyer, uint256 finalPrice);

    function listItem(
        uint256 _basePrice,
        uint256 _minPrice,
        uint256 _maxPrice
    ) public {
        require(
            _minPrice <= _basePrice && _basePrice <= _maxPrice,
            "Invalid price range"
        );

        items[itemCount] = Item(
            msg.sender,
            _minPrice,
            _maxPrice,
            _basePrice,
            false
        );

        emit ItemListed(itemCount, _basePrice);
        itemCount++;
    }

    function makeOffer(uint256 _itemId, uint256 _offerPrice) public payable {
        Item storage item = items[_itemId];

        require(!item.sold, "Item already sold");
        require(msg.value == _offerPrice, "Incorrect offer amount");

        emit OfferMade(_itemId, msg.sender, _offerPrice);

        uint256 aiCounterOffer = dynamicPricing(
            item.basePrice,
            item.minPrice,
            item.maxPrice,
            _offerPrice
        );

        if (_offerPrice >= aiCounterOffer) {
            item.sold = true;
            payable(item.seller).transfer(_offerPrice);
            emit Sold(_itemId, msg.sender, _offerPrice);
        } else {
            payable(msg.sender).transfer(_offerPrice);
            emit CounterOffer(_itemId, aiCounterOffer);
        }
    }

    function dynamicPricing(
        uint256 base,
        uint256 min,
        uint256 max,
        uint256 offer
    ) private pure returns (uint256) {
        if (offer >= max) return max;
        if (offer >= base) return base;

        uint256 counter = (base + offer) / 2;

        return counter < min ? min : counter;
    }
}
```

## Expected Output

- Sellers can list items with a predefined price range.
- Buyers can submit offers for listed products.
- The smart contract evaluates offers using dynamic pricing logic.
- If the buyer's offer is acceptable, the transaction is completed.
- If the offer is too low, the buyer receives a refund and a counteroffer is generated.

## Output Screenshot

![AI-Powered Negotiation Output](https://github.com/RajathuraiK/AI-Powered-Smart-Contract-for-Decentralized-Negotiation/raw/main/output-01.png)

## High-Level Overview

- Demonstrates automated price negotiation using Solidity smart contracts.
- Mimics real-world price negotiations through dynamic pricing algorithms.
- Provides secure and transparent transactions using blockchain technology.
- Can be extended using AI oracles for real-time market data.
- Inspired by AI-enhanced commerce and decentralized auction platforms.

## RESULT

Hence, the smart contract for AI-Powered Decentralized Negotiation was successfully developed and implemented. The contract demonstrates automated price evaluation, counteroffer generation, and secure transaction settlement using blockchain technology.
