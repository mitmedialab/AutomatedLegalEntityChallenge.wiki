Working Notes: https://hackmd.io/7JZ6BpNMT5i1goVmKOoamQ?edit 

# June 24 Working Notes for Automated and Autonomous Legal Entity Hack

* Project Repository: https://github.com/mitmedialab/AutomatedLegalEntityChallenge 

* Working Notes for Scenario Development: https://github.com/mitmedialab/AutomatedLegalEntityChallenge/wiki/Scenario-Development

## Initial Notes on Scenario

I’d suggest doing a quick initial run through with three humans and one simple transaction so everybody gets how it works. 

**Common Facts**
* Principal engages agent to find and purchase a rare book.
* Agent finds book seller and makes an offer
* The seller now becomes the third party.

### Scenario 1

* Third party accepts payment plan proposed by Agent
* Third party delivers book to agent and no money changes hands
* Agent delivers book to principal
* Principal fails to pay after first installment because she claims agent had no authority to bind her to a payment plan. 

### Scenario 2

* Same-ish but third party takes money yet never delivers book to agent

### Scenario 3
* Same-ish but agent absconds with:
* Just book
* Just money
* Book and money
 
What are the rights and responsibilities of each part to each of the other two and how does that play out under each of the three permutations of the scenario. 


## Analysis of Scenarios

Scenario 1:

* If principal was "undisclosed" the agent may (would?) also be liable for the obligation.
* The third party can't "double dip" and get contract amount from BOTH the agent and principal
* If the agent is acting in the scope of its authority from the third party perspective (i.e. apparent/ostensible authority) but if the agent went outside scope of actual authority then the principal may have a claim against the agent, for example, for the money obligation above the set amount that the agent agreed to pay.

Scenario 2:

* Some arguments third party can make: perhaps agent had no authority to accept book on behalf of principal but they would (presumably) still have an obligation to deliver the book to the principal
* Seller could also be liable to principal and/or agent under tort of conversion
* Agent may have breached duty of care to principal by doing insufficient due diligence into seller or structuring transaction poorly (i.e., giving money w/o getting book at same time). 
* Section 7 of the restatement of agency speaks to what needs to happen in specific vignettes when relations break down.

Scenario 3:

* Agent liable to principal -- breach of fiduciary duties, conversion, possibly fraud if this was a premeditated scheme
* Is principal liable to seller for the $ even though agent stole book (and money)? Does it make a difference whether seller knew agent was acting agent for principal and relied on that in transacting? 
* In the scenario where agent stole book but seller got the $, does principal have a claim to get the $ back? [Under English law, maybe: if seller knew or had constructive knowledge (wilfully turned a blind eye; contrived ignorance), then seller may be constructive trustee of the $ for the principal.] 

* Need a good way to identify the legal parties

----------

## Points of Failure {Brenden DRAFT not verified for correctness} 
Fraud
Fiduciary Duty
Incorrect Belief 
Proof of Agreement {How do we know that we agree that we agree}
Presumed Due Diligence
Duty of Care
Agent Absconds with something
Not in Scope of Authority
Failure to recognise poor Intent

## Point of Failure of Transfer {Brenden DRAFT not varified for correctness}
Object not transfered
Information Corrupted
Failure of State Change

## Binding to Kind of Law {Brenden DRAFT not varified for correctness}
Agency Law
Contract Law {e.g. Music}


## Binding To Entity Type
Agency that has duty of care Foundation vs LLc {Beth}



## Action Items for July 8th DAO/AALE Scenario

Beth: Would be helpful to have a high level framework of how agency law works and maybe a simple diagram of the key rights and duties of each party.


## General Notes 


Simplify scenario till it’s basic first year law  school level with no argument over the operation of applicable law and predicted legal results. Then and only then assume the principal is a DAO (say, the dOrg BBLLC of Ori) ask what, if anything, is different in the predicted legal results compared to if the principal was a human. Then swap in. DAO for thé agent and ask the same questions. Then do same for the third party. That would be the way to get a baseline level and at that point a strong and well enough understood foundation should be set for anybody to extrapolate to more (but not too crazy) complex scenarios other areas of law like contracts and torts and property and sales/UCC2, etc.


## Resources:

* Here’s a recent overview of how the roles are defined and how they relate to each other role: https://www.law.berkeley.edu/php-programs/courses/fileDL.php?fID=12067

* For a simpler (but definitely not better) narrative overview see: https://en.m.wikipedia.org/wiki/Law_of_agency?wprov=sfti1



----------------------------

## Misc Notes

##### Tentative Schedule for Call
1) Brief Introductions
2) Walk through scenarios listed above

##### Follow Ups
1) Potentially revisit each scenario in sparknotes/irac format; see "General Notes" above
2) Link vignettes and points w/ restatement of agency 