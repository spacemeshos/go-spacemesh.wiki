## Intro - Proof of Space time

Spacemesh Protocol is a permissionless consensus protocol based on `proof of space time` (POST). We propose it as a viable alternative to consensus protocols based on `proof of stake` (POS) and on `proof of work` (POW) used at the core of cryptocurrencies and smart contracts computers. We are glad to see a discourse emerging in the crypto community about POST as an alternative to POS and POW but we feel that some of the early concerns regarding POST protocols such as the concern about them being susceptible to ASICs just like POW are not well-founded and require a deeper discussion.

> In this blog post, we'd like to attempt to clarify a bit why it is our belief that POST is a viable alternative to POS and POST and address some of the early voiced concerns from the crypto community.

Computation (an activity predominately determined by CPU performance) is used in POW-based blockchains such as Bitcoin and Ethereum to implement a randomized lottery where participants need to perform a large number computations as quickly as possible and incur the real-world cost of these computations. These incurred real-world costs also prevent Sybil attacks on a blockchain protocol as there's a real world cost for participation in mining. Conceptually, a miner node is basically defined by its hashes-per-second (HPS) computational capabilities and its costs include both one-time (or recurring) hardware acquisition cost and on-going operational costs such as hardware electrical power and hardware cooling costs.

These costs are inherently associated with constantly performing these computations over time. All miners constantly race to solve a hash puzzle and the solution provides them with a right to submit a block to the network and to collect transaction fees and mining coin awards for that block. All computation work performed by non-winning miners is essentially discarded. All nodes race to solve the hash puzzle as quickly as they can all the time in order to increase their award expectancy and to increase a blockchain protocol trustless security, as an attacker will need to obtain and sustain for some time at least 33% to 51% of a mainnet total HPS to gain an unfair advantage over honest miners.

The massive incurred energy cost of the Bitcoin and Ethereum mainnets is due to all miners racing to achieve higher performance relative to all the other miners, and due to the energy costs associated with maintaining a hardware system designed to perform high-performance computations 24x7. The energy costs include ongoing CPU/ASICs power consumption costs and the overall hardware cooling costs - both of these costs are inherent to high-performance computation as CPUs produce heat as a byproduct and must be cooled down to maintain the system within operational temperature range. Each POW blockchain uses a different family of hash functions with different parameters for its puzzles but the cost-benefit analysis for POW mining is similar regardless of the hash puzzle specifics.

POW ASICS are dedicated optimized hardware systems providing a cost-effective solution to these puzzles in a way which is at least `an order of magnitude more cost effective` than using general-purpose modern off-the-shelf hardware such as CPUs, GPUs and PC motherboards to compute the same puzzle.

> Spacemesh proposes using digital storage commitments and a race-free consensus protocol as an alternative to POW and POS based blockchains.

Instead of using stake or constantly performing computations, the protocol employs algorithms that enable users to utilize their existing PC storage as their blockchain identity and as their eligibility to mine or validate blocks in a fair manner. Compared to POS-based protocols, Spacemesh does not require stake security deposits, purchasing stake from another party as a permission to participate in the protocol, or stake delegation and is free from some the centralization concerns involved in such protocols. Compared to POW-based protocols, the protocol eliminates the constant energy wasteful computational race between miners.

> POST is a new family of protocols and the crypto community discourse about it is still in its infancy.

That said, we note that one kind of argument against POST is being made by several commenters. We do not relate here to people who argue that `POW is a universal law` because we are scientists who debate claims using both theoretical arguments and practical reasoning based on empirical evidence and tradeoffs and we do not make or debate religious-like claims regarding absolute rules of nature which are not supported by strong scientific argumentation.

## POST concerns and counter arguments

[Jackson Palmer](https://twitter.com/ummjackson) - Product at @Adobe, creator of @dogecoin and a YouTuber is a smart and savvy blockchain developer with a rare talent of articulating complex blockchain tech concepts in concise terms that non-technical people can understand. He recently discussed POST and briefly mentioned Spacemesh in his weekly [Crypto Weekly Youtube show](https://youtu.be/n4ewpNr9B2U?t=31m5s). You can watch the segment here:

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/n4ewpNr9B2U?rel=0&amp;start=1860" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>

Jackson gives two main arguments against POST being a viable foundation for a permissionless blockchain consensus protocol. His first argument goes something like this...

> POST will be susceptible to the same arms race that Bitcoin faces with ASIC because there's still some work involved in the process of proving that space resources were allocated.

> It still gets down to proving that some work is done....

> POST may be a little bit more eco-friendly than POW protocols but not much more friendly...

So the first argument is that there's still some work (computation) involved in the process of proving space so there will not be a significant energy waste reduction with POST over POW.

The argument is flawed because **POST, (at least as it is used in the Spacemesh Protocol) is significantly more eco-friendly than POW** because the on-going computation and computation associated energy costs are extremely low compared to POW.

The work involved in creating a POST commitment is a one-time computational setup phase and not an on-going 24x7 computation, and so there's a significant less work performed in proving space over time than proving a computational entity which constantly tries to solve expensive hash puzzle.

The energy-consumption heavy setup phase in POST is bounded by constant time parameter. It only needs to be performed once per entity and has no expiration date.

> The ratio between the energy wasted in POST and the energy wasted in POW approaches zero the longer a node participates in the consensus protocol.

The next argument is that...

> ...POST could result in a similar arms race which we have right now where people buy storage to prove they have space...

This point needs clarification - while it is true that nothing stops an entity from purchasing a large amount of storage to increate their POST commitments, including whales entities. This purchase still doesn't make their rewards super-linear or close to exponential like in ASIC mining compared to everyday people that use their existing PC and hard-drives.

While some economics of scale do apply for HDD purchases, the expected reward of whales is still linear to non-whales because they will not able to achieve an order of magnitude or better cost effectiveness over regular validators at home. To achieve an exponential advantage, a breakthrough in digital storage will be needed and kept away from the general storage market - more about this scenario later in this post...

This is far from the situation with ASIC mining where a large R&D budget may yield an ASIC that is an order of magnitude more cost-effective than what home miners, using generally available equipment use. This is actually more or less what most likely happened with Bitmain's Ethereum miner product which is up to x5 to x10 more cost-effective than a rig made from off-the-shelf generally available hardware components.

POST is significantly better than POW in this regard.

In a blockchain network there will always be an arm race between decentralization vectors and centralization vectors as no one can be technically censored from joining the network if they allocate the required resources.

> The main question is how protected are decentralization actors from the centralizing actors and POST gives us good results compared with any other known PC-attached resource.

## The Mythical POST ASIC
[Tushar Jain](https://twitter.com/tusharjain_) and [Dhruv Bansal](https://twitter.com/dhruvbansal) recently discussed proof of space time protocols in the [ Conversations with Multicoin Capital podcast](https://multicoin.capital/2018/05/30/podcast-tushar-and-dhruv-discuss-asic-mining-chia-and-mining-decentralization/).

[Listen to Podcast](https://itunes.apple.com/us/podcast/conversations-with-multicoin-capital-dhruv-bansal/id1337809097?i=1000412574576&mt=2)

The main claim about POST is that like what happened in POW, POST ASICS are unavoidable and therefore POST does not provide a significant improvement over POW.

They argue that it is likely that economically rational parties (who are only concerns about profitability when making protocol decisions and allocating capital) will come up with a way to achieve at least an order of magnitude improvement over general-purposes storage devices, and by doing so they will gain an unfair advantage over validators at home that use their existing purchased hard-drives for a POST commitment.

It is important to clarify that a POST ASIC, at least as far as the Spacemesh protocol is concerned, is not an ASIC that provides an order of magnitude better I/O performance than general purposes HDDs because I/O speed is not a factor in determining a POST commitment.

A POST commitment is a measure of allocated storage using computation over a period of time from another time reference. Having a x10 faster hard-drive does not generate x10 revenue over a x10 slower hard-drive as long as the slow hard drive meets baseline requirements such as a minimum random access performance.

### So how will an ASIC for POST look like?

> An ASIC for the Spacemesh protocol POST commitment will need to be a random access storage device that is an order of magnitude cheaper in cost per bytes compared to a general-purpose HDDs.

IDDO's argument:
We argue that this imaginary Spacemesh ASIC will be useful as a general-purpose storage device even with a much slower IO than HDDs. So it is not really an ASIC - a hardware optimized only for Spacemesh and not useful for any other kind of usage. TODO: elaborate this - I won't sell it...

### Designing a POST ASIC

Building the Spacemesh ASIC will require a breakthrough in digital storage R&D as well as a manufacturing pipeline that will be competitive with existing storage manufacturing costs.

Let's have a look at the global storage market...  

SSDs R&D goes back to the 80s and magnetic storage R&D goes back to the 50s'. There are several big corporations with significant yearly R&D budgets such as IBM, WD, Seagate, Toshiba, Samsung and Micron.

- The top 8 storage companies had [$73B revenue in 2017](https://www.storagenewsletter.com/2018/02/28/analysis-top-worldwide-storage-companies-in-2017/)
- Global demand for storage [is increasing](https://www.emc.com/leadership/digital-universe/2014iview/executive-summary.htm)
- The enterprise storage market [grew 34.3% during Q1 2018](https://www.idc.com/getdoc.jsp?containerId=prUS43964118)
- [93 millions hard drives were shipped in Q1 2018 ](https://www.statista.com/statistics/275336/global-shipment-figures-for-hard-disk-drives-from-4th-quarter-2010/).
- Hard drives (both magnetic and SSD) are expected to reach [690 million units sales a year in 2021](https://www.statista.com/statistics/285474/hdds-and-ssds-in-pcs-global-shipments-2012-2017/)

> It is likely that a commercialized breakthrough in storage cost effectiveness will generate billions of dollars of revenue a year for the entity developing the IP needed and able to create a cost effective manufacturing process for the new technology.

If one examines the cost effectiveness of storage then you'll notice that despite large multiyear r&d investments, the cost per GB for HDDs is actually [flattening out](https://www.storagenewsletter.com/2018/02/28/analysis-top-worldwide-storage-companies-in-2017/) and that this is a [multi-year trend](https://www.backblaze.com/blog/hard-drive-cost-per-gigabyte/).

<img margin="auto" width="80%" src="/content/images/2018/06/cost-per-gb.png"/>

Source: https://www.backblaze.com/blog/hard-drive-cost-per-gigabyte/

This is strong empirical evidence that the breakthrough needed to created a POST ASIC has eluded all storage corporations r&d organizations for a long time, and that it is hard and more expensive to achieve such breakthrough.

The R&D budgets to create a storage cost effectiveness breakthrough have already been deployed over multiple years as the economic incentive for such a breakthrough is significant.

In other words, billions of dollars in R&D are allocated to solve this problem and there's already a significant financial incentive to solve it.

These facts obviously do not mean that such a breakthrough is impossible, they just indicate that it is very unlikely and most likely very expensive.

Try to compare this situation with the commonly quoted figure of ~$10M USD R&D budget for designing and manufacturing an ASIC to solve a specific hashing algorithm that is x10 cost effective than a CPU or a GPU and the likely fact that no real R&D funds were or are allocated to optimize blockchain hash functions outside of the blockchain mining hardware world.

Another argument made in the podcast is that a POST commitment ASIC may be quite different than a general purpose digital data storage device. This implies that a breakthrough in storage cost effectiveness is not necessary to build such an ASIC.

This is highly unlikely since the fundamental problem of storage is storing more bits in less space with a cheap manufacturing process. e.g. The core cost per GB metric.

The surrounding mechanisms to provide a full-featured I/O are required by POST as well as by general-purpose applications - e.g. seek in a file, read from a file offset n bytes, etc...

So, a development of a POST commitment ASIC which does not provide an order of magnitude better HDD is quite hard to imagine.

In other words, the core innovation needed for an order of magnitude more cost-effective storage can also be utilized for many use cases of general-purpose storage without additional significant r&d costs. POST commitment processing, as well as almost all other usage of storage involves standard random-access file IO (seek, read and write operations).

## Revenge of the cloud whales - what about dedicated cloud POST farms?

It will always be more profitable for a home validator to use his existing PC and existing HDD free space than a cloud storage provider with dedicated computers and storage. This is due to the fact that the home validator has zero hardware costs for POST commitments compared with the cloud provider. His only cost is keeping his PC up 24x7 instead of turning it off when not used. In case of Spacemesh coin validation becomes highly profitable due to coin fiat value, cloud storage providers may start validating using their hardware. When this happens the frequency of the award will go down as the total amount of POST commitment grows until it may no longer be profitable on a monthly basis to use dedicated hardware for validating. TODO: further develop this model. In other words, cloud storage providers joining the network (a centralization force) lowers each entity monthly awards and this trend may continue until a steady state where only validating using equipment purchased for other purposes such as a PC at home is profitable.

## Hard Disks Manufacturing Eco Impact Concerns
Another argument against POST is that there's negative eco impact due to the process of manufacturing digital storage devices. A similar argument was made against electrical cars due to the harm to the environment involved in manufacturing batteries.

While true that there's a negative eco impact on the environment due to waste and energy consumed in manufacturing hard drive, it is hard to see how much impact the usage of drives for blockchain will have on it. There are few key factors to consider here.

1. About 400 millions of hard-drives are sold every year and the demand of both organizations and individuals for digital storage is growing (https://www.statista.com/statistics/275336/global-shipment-figures-for-hard-disk-drives-from-4th-quarter-2010/). It is hard to see how tens of thousands or even hundreds of thousands of drives used for POST are going to significantly impact the number of hard drives manufactured every year. So in fact, with low impact, the eco impact of POST due to drives manufacturing is negligible.

2. Hard drives used in POST have utility and benefits beyond POST - e.g. only a portion of a storage device that is used for storing useful data can be used for POST while this is not the case with POW ASICS which have 0 useful utility while they operate minings.

3. The storage space claimed by a POST commitment is reusable for useful data storage. In other words, users can claim back storage allocated to POST to get real utility from the same device. This is not the case with POW ASICS.

## Attacking a POST blockchains

No blockchain is absolutely secure. Blockchains are only secure up to an attacker budget.

An irrational attacker may easily bring down today's commercial blockchains with a sufficient budget even without finding a zero-day exploit in its consensus protocol.

For example, flooding a blockchain network with bogus transactions by paying the transaction fees can easily drive down usability and drive up transaction fees to a point of making a blockchain unusable. Constantly spending large amount of money on such transactions can cripple a blockchain network while the attacker has budget to continue the attack.

A 33%-51% hashing power attack on POW networks is always possible for a sufficiently funded attacker.

So, attacking the Spacemesh consensus protocol on the POST level means keeping a breakthrough in storage r&d secret and using it to achieve a majority of POST commitment on the Spacemesh mainent over a period of time.

The cost and profit of this attack needs to be compared with the lost expected revenue from selling the storage devices on the open market as a general-purpose storage devices.

A rational attacker will ask him or herself how can I profit more? by taking over Spacemesh or by taking over the global market for general purpose storage (at least a $100B USD a year market)? An irrational attacker doesn't need to use ASIC to take over the Spacemesh mainnet - he or she will just need to buy enough storage on the market to obtain a majority of POST commitment on the mainent - and this has a cost, similar to the cost associated with irrationally attacking a POW based blockchain.

## Summary
We are not arguing that Spacemesh is ASIC free, We claim that the Spacemesh protocol is by far more ASIC resistance than POW protocols and ASICs is a much less centralization and unfairness concern for Spacemesh.

We outlined how an ASIC for Spacemesh will look and feel like and what is the high level economic considerations involved with such an invention and we presented several strong arguments why it is highly-unlikely and considerably more expensive for such an ASIC to be created.

In terms of a real-world resource that is attached to Internet nodes today, there is no alternative resource such as free disk space that exists and that can be used as the basis of a blockchain consensus protocol. In other words, free space on existing computers is the best candidate for a consensus protocol that doesn't rely on computational race-full games. An important difference between the energy costs of storage vs. computation is that after a POST commitment was created, there's negligible costs to maintain it. In Spacemesh, the cost is essentially creating a NIPST (non interactive proof of space time) but this is the subject of another hopefully soon to be written blog post...
