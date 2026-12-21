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

We define a new extensible `f5` address type.  


## Design Rationale
<!--The rationale fleshes out the specification by describing what motivated the design and why particular design decisions were made. It should describe alternate designs that were considered and related work, e.g. how the feature is supported in other languages. The rationale may also provide evidence of consensus within the community, and should discuss important objections or concerns raised during discussion.-->

### Extensibility

### Not using f4

### Choice of leanXMSS and leanSPHINCS 

### Introducing before aggregation 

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
