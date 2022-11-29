Welcome to the ApexUtils wiki!
# MapUtility
## Why this tool.
Creating appropriate mappings from kess to values is one of the main activities during software development With the help of such assignments, the limits specified by Salesforce can be dealt with. Also complicated business logic can be implemented.
By default, APEX provides only a single mapping implementation. Creating a map from record I’d to record from a list of records. Any implementation beyond that must be recreated on a case-by-case basis.

## Challenge
The repetitive development of such logic is error-prone on the one hand and must therefore be tested each time. On the other hand, it leads to a code base in which passages that are very similar to each other but never the exact same appear again and again. In addition, tests never relate exclusively to checking decision criteria, but always include a check for the repetitive structure generation. Also, it's not always Salesforce records that are meant to be associated in this way.
A general and reusable logic should now take over the creation of defined structures and receive the individual decision criteria from the calling business logic.

## Solution
The creation of an assignment has been broken down into its logical components. Examples include: "Which datasets should be taken into account?" or "Should one or all records be considered for the same key?"
Each of these components is implemented by the calling business logic and given to the general logic via an interface.
The correct interpretation of the received interface implementations as well as the referential integrity are ensured via APEX tests, which are also executed with every change via a CI/CD pipeline in CircleCI.



## key features 
- mapping of class instances as well as SObjects
- change of map structure does not require rewriting of map creation 
- keys can be results of methods
- reusable mapping criteria

## Thought's on creating a map

