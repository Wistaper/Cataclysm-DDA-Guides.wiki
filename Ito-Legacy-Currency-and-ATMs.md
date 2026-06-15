# The State of ATMs, Cash Cards, and Money

If you're migrating from previous stable releases, you might notice that banking and economy mechanics have been drastically revamped to better reflect the lore of the Cataclysm. 

## ATMs are Dead
All Automated Teller Machines (ATMs) across the map have been rendered unusable (`f_atm_off`). The logic is simple: the world has died for a month now. The global power grid has collapsed, and there's obviously no internet to connect to central banking servers. Without the ability to verify accounts or process transactions, ATMs are now just heavy piles of scrap metal. You can safely deconstruct them for electronics, sheet metal, and other spare parts.

## Dealing with Cash Cards
With ATMs out of the picture, you might wonder how you're supposed to consolidate or manage your cash cards. In previous versions, you would use an ATM to transfer balances onto a single card. That is no longer necessary.

### 1. Auto-Pooling at Vending Machines
Vending machines have been updated to do the math for you. When you interact with a vending machine, the game will seamlessly pool the "money" ammo across **every cash card currently in your inventory**. If an item costs $2.00, the machine will automatically deduct that amount from whatever cards you're carrying.

### 2. No Reload/Unload
Cash cards now have the `NO_RELOAD` and `NO_UNLOAD` flags, which means you cannot manually move money from one card to another. 

### 3. Inventory Management
Since you can't merge cards manually, the solution is simple: **just hoard them**. Put all the cash cards you find into your wallet. They are incredibly small (0 volume) and virtually weightless, so having a wallet full of dozens of them isn't an issue.
Once a cash card hits a $0 balance, it is useless. You can drop it, throw it away, or deconstruct it into plastic chunks.
