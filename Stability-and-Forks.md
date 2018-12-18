The following paper (particularly section two) provides a thorough overview of key blockchain concepts to date from an economics (game theory) perspective.  

> [The blockchain folk theorem](https://www.tse-fr.eu/sites/default/files/TSE/documents/doc/wp/2017/wp_tse_817.pdf) (Biais, Bruno, et al., 2018 January)  

If you don't have time to read 71 pages, an attempt has been made to summarize the paper (below).  

***

From the abstract:  
> If reliable and stable, [blockchains] could offer a new, cost effective way to record transactions, but are they?  

From the intro:  
> The main issue we address is whether public blockchains can be expected to generate stable consensus: Is such consensus a necessary by-product of the blockchain protocol? Or could the blockchain protocol lead to the emergence of different, competing, versions of the ledger?  

An assertion on "reliability" leading up to the definition of "stability":  
> [...] forks could make the ledger less stable, reliable and useful, as they could create uncertainty about the
distribution of property rights.  

Definition of "stability":  
> As argued by Nakamoto (2008), proof-of-work generates a stable consensus, or in other words, a single chain, if miners always take the last solved block as the parent for their next block.  

But since they already know persistent forks exist:  
> In practice, as discussed in the next section, there have been several forks, some of which have persisted until now.  

This paper is probably more about analyzing forking behavior:  
> We endeavour to understand the economic forces at the root of forks, and why the blockchain protocol does not seem to always be successful at avoiding forks.  
(... Naturally, this triggers an exploration of the pros and cons of how consensus or other cooperation is incentivized, which I think constitutes the bulk of the paper.)  

Proof of work consensus is not "cost effective", primarily because:  
* > The blocks in the chain eventually abandoned are orphaned. They have been mined in vain, and the corresponding computing power and energy have been wasted.  
* > Because the difficulty of the mining process is adjusted upwards when the total computing capacity in the network increases, a miner’s investment in computing power exerts a negative externality on all other miners. This gives rise to an arms race in which each miner ends up over-investing [...]  
(... but also for other, possibly less notable, reasons.)  

Meanwhile, from the conclusion:  
> Miners’ incentives are key to the production of a robust consensus in a blockchain. This paper shows that, while miners benefit from coordinating on a single chain, thereby maintaining consensus, coordination motives
can also lead to abandoning portions of the blockchain. This can jeopardise the blockchain’s key function, i.e., producing a stable and immutable history of transactions.  

The rest of the conclusion:  
* proof of work is problematic, but proof of stake has its own problems  
* decentralization has problems, but so does centralization  