---
fip: "<to be assigned>" 
title: f5: a native post quantum address type 
author: "@ZenGround0"
discussions-to: https://github.com/filecoin-project/FIPs/discussions/1333
status: Draft
type: Technical | Core
created: 2026-12-17
---

<!--You can leave these HTML comments in your merged FIP and delete the visible duplicate text guides, they will not appear and may be helpful to refer to if you edit it again. This is the suggested template for new FIPs. Note that a FIP number will be assigned by an editor. When opening a pull request to submit your FIP, please use an abbreviated title in the filename, `fip-draft_title_abbrev.md`. The title should be 44 characters or less.-->

# FIP-xxxx: f5: a native post quantum address type

## Simple Summary
<!--"If you can't explain it simply, you don't understand it well enough." Provide a simplified and layman-accessible explanation of the FIP.-->
Introducing post quantum secure non-ecc based signatures schemes to filecoins native addresses 

## Abstract
<!--A short (~200 word) description of the technical issue being addressed.-->
We propose an extensible f5 address type for post quantum secure signing of filecoin messages.  We propose introducing two concrete schemes leanSPHINCS and leanXMSS as members of the f5 address class at `f50` and `f51`.

## Change Motivation
<!--The motivation is critical for FIPs that want to change the Filecoin protocol. It should clearly explain why the existing protocol specification is inadequate to address the problem that the FIP solves. FIP submissions without sufficient motivation may be rejected outright.-->
There is not yet any public confirmation of breaks to ECC or a cryptographically relevant quantum computer.  However we cannot ignore signals that advances in ECC cryptanalysis appear at least somewhat likely, especially given this year's rapid AI assisted mathematics revolution.  We need to be prepared for radical changes in the cryptography landscape.  To do this we are updating the protocol so that users can choose to rely on weaker assumptions.  Although out of scope of this change we will note that further changes are of course necessary to the Filecoin protocol itself and will soon follow in other FIPs.

## Specification
<!--The technical specification should describe the syntax and semantics of any new feature. The specification should be detailed enough to allow competing, interoperable implementations for any of the current Filecoin implementations. -->

We define a new extensible `f5` address type: `[0x5 (f5 address class)] || {leb128(signature-id)} || {sub-address}`.

In text, this address will be formatted as `f5{decimal(signature-id)}{base32(sub-address || checksum)}` where `checksum` is the blake2b-32 (32bit/4byte blake2b) hash of the address in its binary representation (protocol included). This is the same checksumming approach used in the textual representation of f1-f4 addresses.

### Signature ID 
The signature id defines the signing algorithm used by the address.  All inhabitants of f5 signature algorithms  MUST be believed to be post quantum secure.  We propose initiating the f5 address class by adding two ids:

*--------------------------*
| ID |  Signing Algorithm  | 
*--------------------------*
| 0  |  leanSPHINCs        |
----------------------------
| 1  |  leanXMSS           |
----------------------------

## Design Rationale
<!--The rationale fleshes out the specification by describing what motivated the design and why particular design decisions were made. It should describe alternate designs that were considered and related work, e.g. how the feature is supported in other languages. The rationale may also provide evidence of consensus within the community, and should discuss important objections or concerns raised during discussion.-->

### Extensibility

The industry is in the process of a large shift to post quantum secure signing algorithms.  Although there is a long history behind hash based signatures and significant research and standardization work behind the family of signing algorithms we are introducing in this FIP, this is potentially a research area with rapid advancements in performance, security and useability.  For example a recent bitcoin BIP proposing adoption of the SHRINKs combined singing framework is a promising direction we may eventually consdier.  We want to make high quality and quick decisiosn while making it as easy as possible for our network to leverage advancements.  

Having an entire f5 address class for post quantum secure signatures makes future changes introducing new signing algorithms slightly eaiser.  It also provides an important communication channel to users of filecoin native addresses.  People only need to learn once that f5 addresses are our post quantum addressing solution.  Then any future additions to the address class will not require new communications as would be the case if we extended by way of f5,f6,f7,... 

### Not using f4

Filecoin already has an extensible f4 address class.  However this is not particularly well suited to our needs here.  In this case there is no added benefit to delegating our post quantum signing to an on chain actor over encoding our algorithm choices in addressing libraries as we do for f1 and f3 addresses.  There is no need for the placeholder actor machinery for native filecoin addresses.  Furthermore the formal deprecation of any credible path towards user WASM actors in fip-0123 limits the utility of f4 address managers.

### Choice of leanXMSS and leanSPHINCS 

#### Hash vs Lattice

The major choice when updating to post quantum signatures is between lattice based algorithms like ML-DSA or FALCON and hash based signatures like those chosen here.  A line of thinking we find convincing is that cryptographic hash functions are by definition an essential primitive for blockchain systems.  Relying on hash assumptions for new primitives is in this sense the weakest assumption possible.  Recent theoretical advances in structured lattice problems don't actually break anything but they highlight the real possibility that moving to new assumptions introduces a new set of risks.  In the current turbulent cryptographic environment minimizing exposure to new risk feels prudent.

We are open to adding lattice based signature ids to the f5 address space in future FIPs if efficiency or security analysis advances make the trade off worth it.

#### lean signatures 

We've decided to adopt ethereum's parameter choices and refinements on XMSS and SPHINCS+ rather than using the related NIST standards.  The reasons are simple and convincing.  We are in a very similar situation to other blockchain networks and blockchain specific parameter choices are going to work better for us than more general standards.  Ethereum's successful network, broad reach and excellent research community are things we would like to rely on.  

Our choice to adopt both SPHINCs and XMSS variants is primarily about useability vs performance tradeoffs and there is a bit more written on this under [product considerations](#Product Considerations).

### Introducing new signatures before aggregation 

This FIP introduces f5 signatures with over 10x signature size compared to existing addresses.  As users adopt this will have an impact on chain bandwidth.  An alternative to the approach in this FIP is to wait until we have a signature aggregation scheme in place to readily handle historical highs of network traffic under full f5 address load.  

We've opted to introduce f5 addresses before solving this problem.  Existing network traffic is fairly low compared to historical values.  Rough estimates from the ethereum community are that aggregation schemes need ~100 messages before breaking even and at current traffic Filecoin is not often meeting that threshold.  

Aggregation schemes are quite complex and will need both implementation and design time.  We think the prudent tradeoff is to move quickly enabling post quantum secure token holding while addressing scalability issues in future upgrades in response to observed congestion problems.

## Backwards Compatibility
<!--All FIPs that introduce backwards incompatibilities must include a section describing these incompatibilities and their severity. The FIP must explain how the author proposes to deal with these incompatibilities. FIP submissions without a sufficient backwards compatibility treatise may be rejected outright.-->
This FIP is trivially backwards compatible with nv30.  This FIP is unrelated to deprecating any address types.  This FIP is unrelated to any changes in the FEVM system or eth compatible f4 / fevm addresses.

## Test Cases
<!--Test cases for an implementation are mandatory for FIPs that are affecting consensus changes. Other FIPs can choose to include links to test cases if applicable.-->
* Sending to an unclaimed f5 address
* Sending from an f5 address 
* Using f5 address as miner actor control address 
* Signature test vectors for leanSPHINCS
* Singature test vectors for leanXMSS 

## Security Considerations
<!--All FIPs must contain a section that discusses the security implications/considerations relevant to the proposed change. Include information that might be important for security discussions, surfaces risks and can be used throughout the life cycle of the proposal. E.g. include security-relevant design decisions, concerns, important discussions, implementation-specific guidance and pitfalls, an outline of threats and risks and how they are being addressed. FIP submissions missing the "Security Considerations" section will be rejected. A FIP cannot proceed to status "Final" without a Security Considerations discussion deemed sufficient by the reviewers.-->
This FIP is written to proactively improve the network's overall security posture for 2027.

## Incentive Considerations
<!--All FIPs must contain a section that discusses the incentive implications/considerations relative to the proposed change. Include information that might be important for incentive discussion. A discussion on how the proposed change will incentivize reliable and useful storage is required. FIP submissions missing the "Incentive Considerations" section will be rejected. An FIP cannot proceed to status "Final" without a Incentive Considerations discussion deemed sufficient by the reviewers.-->
This FIP is unrelated to any network incentives.

## Product Considerations
<!--All FIPs must contain a section that discusses the product implications/considerations relative to the proposed change. Include information that might be important for product discussion. A discussion on how the proposed change will enable better storage-related goods and services to be developed on Filecoin. FIP submissions missing the "Product Considerations" section will be rejected. An FIP cannot proceed to status "Final" without a Product Considerations discussion deemed sufficient by the reviewers.-->
Choosing to implement both leanSPHINCs and leanXMSS is motivated by a useability / efficiency tradeoff.  Signature schemes built on the SPHINCS framework are stateless which provides a significant useablity benefit to non-expert signers.  The tradeoff is that it is significantly less efficient.  leanXMSS is a useful primitive for power users who are mature enough to handle the operational complexity of a stateful signature scheme in order to save on gas costs and improve network efficiency.  I expect storage provider operators to adopt leanXMSS addresses and most token holders to adopt leanSPHINCS addresses.

The larger signature sizes and therefore high gas costs associated with f5 addresses will have a negative useability impact. This cost pays for a significantly stronger set of security guarantees.

Since this process is opt-in users of the filecoin protocol (token holders, operators, wallet implementers etc) will have time to adjust.

## Implementation
<!--The implementations must be completed before any core FIP is given status "Final", but it need not be completed before the FIP is accepted. While there is merit to the approach of reaching consensus on the specification and rationale before writing code, the principle of "rough consensus and running code" is still useful when it comes to resolving many discussions of API details.-->

The implementation has not yet started.  A rough sketch of the pieces that will need to be in place follows:
* updates to go-address implementing f5
* FVM, lotus, forest support for new f5 address
* Lotus and forest wallet integration with leanSPHINCS libraries
* Lotus and forest wallet integration with leanXMSS libraries
* Significant testing of the above 

Wallet implementations using these new schemes, i.e. ledger and glif wallets, are out of scope for this FIP.  This is an essential step following this FIP's implementation and perhaps warrants an additional FRC.


## TODO
<!--A section that lists any unresolved issues or tasks that are part of the FIP proposal. Examples of these include performing benchmarking to know gas fees, validate claims made in the FIP once the final implementation is ready, etc. A FIP can only move to a “Last Call” status once all these items have been resolved.-->
Although we are confident in our recommendations of leanSPHINCS and leanXMSS consideration of other signing schemes is quite welcome at this point.  Similarly alternative proposals for the extensible address scheme are welcome.  

There is some uncertainty in our timeline regarding implementation dependent on audits and ecosystem confident in the underlying libraries we plan to use.  This FIP's goal is to propose a plan early and implement it in a way that makes sense prioritizing safety.  We won't be upgrading to f5 addresses until we are absolutely confident in the libraries implementing the new signing algorithms.  If the industry appears likely to or undertakes a pivot to other hash based schemese we will likely follow suite changing our plans and the text of this FIP.

## Copyright
Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
