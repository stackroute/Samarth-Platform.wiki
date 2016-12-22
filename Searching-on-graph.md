## Searching data on Graph

### Functionality

1. ***Relational Search***: Using Graph Database would let us search for a most imperative relation between two nodes depending upon relation of the nodes with the other nodes. If A-->B and B-->C then it can be induced that A-->C.
2. ***Bidirectional Search***: The Placement coordinator should be capable of searching the jobs for the candidates and the candidates with a particular skill for the job provider.This way a candidate will get a recommended job and the job provider will get the recommended candidates.
3. ***Invalid Search***: The search may result in zero results or any other error may cause the result to be displayed as null.This functionality should cater to those cases and should handle them properly.

###Views of Searching Data on Graph

* The first view would have a skill as a query parameter and based upon that skill a job provider results will be shown in grid-list(proposed) view.
* This list view will have detailed description of the job and any other relevant information that would be required.
* The Search for the candidates on a particular job will also be based on the skill query parameter but this would generate a response for candidates and they will be shown on card(proposed) view.


### Roles using the Searching on Graph

* The Placement Coordinator is assisted by this automated search and based on the search results he can recommend the jobs and candidates and vice-versa.
* The search needs to be fully automated and should not involve any discrepancies.
* The admin can also look at the work produced by the various Placement Coordinators and it would be better to search them on the graph.