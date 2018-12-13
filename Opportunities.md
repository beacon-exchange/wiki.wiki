This is not intended to be an exhaustive theory or analysis of all the opportunities we anticipate will be available through the Beacon system. We simply want to illustrate some of the lower-hanging fruit available for liquidity takers and liquidity providers ("market makers").  
***

## Scavenging  

Scavengers collect forfeiture fees specifically through submitting trade cancellations to the Beacon Smart Contract. They must have sufficient acquisition assets to lock up for the duration of the Challenge Period and must be able to quickly identify which ITT belongs to any Cancellations that are published on the Beacon network to match for submission.  

This is a low-risk steady-reward opportunity. Miners may have advantages here as miners decide which transaction to include in the blockchain, so if multiple parties (Scavengers) attempt to submit the same cancellation with the same ITT at roughly the same time, the consensus protocol decides which one actually gets processed by the Beacon Smart Contract. Everyone else gets whatever remains in unspent gas costs refunded to them.  

Scavengers are still responsible for conducting basic due diligence to ensure that their counter-party has sufficient assets available to dedicate toward (i.e. cover) the forfeiture fee lockup. (For illustrative purposes, refer to Bob's role in Section 2.4.)  

## Challenging  

Challengers aim to collect forfeiture fees while risking their assets in trade(s). They don't know for sure that the liquidity provider doesn't want to go through with the full asset trade posted in their ITT, but they look for indicators that the liquidity provider will likely cancel. Examples of this may include:  
   1.  Insufficient base assets connected to the liquidity provider's account (but sufficient assets to cover the forfeiture fee): Call their bluff by initiating a Challenge -- risk of tight timing / turnaround of assets in the account that brings the base assets amount back up to a sufficient level for the full lockup  
   2.  Sudden volatility in exchange rate for the trading pair being quoted in the ITT: The liquidity provider may end up canceling or allowing the Challenge Period to expire in order to hold onto their base assets or to get a better deal in a fresh ITT -- risk of the liquidity provider being unaware or unaffected by the exchange rate movement  
   3.  The ITT issuing node is offline: Initiate Challenges on ITTs with short Challenge Periods -- risk of the ITT issuing node coming back online before the Challenge Period expires  
   4.  A Withdrawal Period is initiated: Initiate Challenges on all (or only strategic) outstanding ITTs for that node/account involving that base asset or the asset the forfeiture fee is denominated in -- risk that the ITT being Challenged is actually unrelated to the withdrawal in the eye of the liquidity provider  
  
Depending on the strategy, this can be a low- to moderate-risk opportunity. Such strategies aren't as heavily dependent on being able to jostle to the accepted/included transaction position, so there can be less emphasis on the advantages of miners and more emphasis on identifying which Challenges to initiate (and which ones to refrain from).  