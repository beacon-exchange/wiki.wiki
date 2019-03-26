This article provides a good overview of how orders can be front-run with decentralized matching engines:

   https://blog.0xproject.com/front-running-griefing-and-the-perils-of-virtual-settlement-part-1-8554ab283e97

The Beacon Protocol begins to take a divergent stance shortly after that section, but the results of the "(very) rough analysis of EtherDelta trades" is particularly interesting.

***

For those who are tired of walls of text, here's a talk about front-running in the context of blockchain security (November 2018):

   https://m.youtube.com/watch?v=SomXtPZHaP0

The more official one is buried here (slides 648-747) with some extra slides in there:

   https://slideslive.com/38911427

or as an outtake here:

   https://slideslive.com/38911605/smart-contract-security-incentives-beyond-the-launch

The trimmed down slide presentation can be found here:

   https://docs.google.com/presentation/d/1NLZTotJRsBE1uN7-QJNcKdQF2l976fZpCZe5HazlZ0A/edit?usp=sharing

In fact, it references the (August 2017) article at the top on slide 38.

To provide context (relative time benchmarking) for slide 43:
* https://etherscan.io/chart/etherprice
* Block [4159000](https://etherscan.io/block/4159000) (Aug-15-2017)
* Block [4509000](https://etherscan.io/block/4509000) (Nov-07-2017)
* Block [4639000](https://etherscan.io/block/4639000) (Nov-28-2017)
* Block [4929000](https://etherscan.io/block/4929000) (Jan-18-2018)
* Block [5519000](https://etherscan.io/block/5519000) (Apr-28-2018)
* Block [5799000](https://etherscan.io/block/5799000) (Jun-16-2018)
* Block [6139000](https://etherscan.io/block/6139000) (Aug-13-2018)
* Block [6489000](https://etherscan.io/block/6489000) (Oct-10-2018)

As you can see on slide 55, around the time that Beacon Exchange was announced, the community was (is?) still hung up on "centralized order books" by which it sounds to be shorthand for "centralized (continuous?) limit order books with centralized matching". The presenter seemed pressed for time, so perhaps a stronger case could've been made there if time permitted, but even outside of the context of Beacon Exchange opting for a self-matching approach (you are your own auctioneer), the argument being made in the presentation that centralized order books are fundamental seems a bit un(der)substantiated. (Perhaps leaving room for the [Submarine Send hypothesis](https://slideslive.com/38911925/defeating-frontrunners-with-submarine-sends) alluded to earlier in the talk.)

Another point that was glossed over is why a liquidity tax paid by users might be problematic. So here's a quote from the [slide presentation](https://faculty.chicagobooth.edu/eric.budish/research/HFT-FrequentBatchAuctions-Slides.pdf) that was being referenced there:

> * Clarifcation
>    * Our results do not imply that on net HFT has been bad for liquidity or social welfare
>    * Our results do say that sniping is bad for liquidity and the speed race is socially wasteful

Zooming out a bit: In its simplest form, liquidity provision solves for the issue of lack of double-coincidence of wants. Liquidity providers take on either inventory risk (for example, overstocking on a cryptocurrency/token that can't be sold later at cost or for profit) or the potentially unlimited downside risk of being unable to make good on short sales (conducted to acquire inventory temporarily). This is a value-add service for market participants who want to execute trades quickly, just as much as convenience stores charge a markup for stocking items closer to the places where you spend your time. The problem, perhaps, is when such intermediate services are required via being baked into the system instead of an optional service for market participants (and how these services are delivered is often are unknown to retail investors). To bridge: The excess referenced in the [paper](https://academic.oup.com/qje/article/130/4/1547/1916146) only focuses on the extra transactions inserted between trades that are not actually solving for the lack of double-coincidence of wants. (Note that the paper itself examines various mechanisms for introducing a tax as potential methods of offsetting the excess/wasteful activity, how those taxes would be calculated, and their potential side effects.)

Other memorable tidbits:
* http://hackingdistributed.com/2017/08/28/submarine-sends/ (Encapsulates the types of things we considered early on during the course of coming up with Beacon Exchange.)
* http://frontrun.me/ (Data project / ongoing monitoring of bot activity in Ethereum ... slow to load)
* "Let's break out of technological determinism" (slide 93) ... or don't use it as an excuse to disregard user experience and recklessly release potentially harmful technologies into the ecosystem at least.
* "As a community, we are poised to reinvent the same system these technologies purport to escape." (slide 92) ... it can be tough to break out of the cycle of reinventing the same systems we are so used to having around, even when we have the opportunity to do better by creating something very different from the ground up.
* "Any more complex mechanisms or any form of substantial complexity is inscrutable." (slide 89, spoken) ... arbitrarily or unnecessarily complex systems are difficult to reason about, so non-experts must rely on experts to keep each other accountable or move toward simpler systems (away from the experts-reliant systems)

Based on this presentation, there does seem to be support in some corners of the community for the notion of more reasonable and organic incentive structures.