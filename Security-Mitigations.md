This page offers a view of possible technologies and actions that can be applied to contact tracing applications in order to mitigate the security vulnerabilities it creates. As this concerns are not only software related but impact society and individual, suggested legal and policy actions are also taken into consideration. 

A third column is included for pointing at the negative impact the mitigation could have in the application functionality or even other mitigation. Some of the actions are also mutually exclusive 

| Concern | Mitigation | Balance |
| ------------- | ------------- | ------------- |
| **Mass surveillance**  | Expire and delete old data | Long term studies  |
| | No central repository | System might not cause an impact on an epidemiological level, limited scope of action |
| | Computationally expensive to calculate traces | Higher resource need, rate limit on volume tracing  |
| | Traces request must be open to audit| Individual secrecy might be reduced, as the trace request might leak directly or indirectly private subject information|
| | Push for regulation of the period of time the application is required and the legal framework it operates from| Application gets tied to political debate and national security concerns, this could limit the usage and deployment of the application|
| **Individual surveillance**  | Delay data synchronization | Can make response to an epidemic focus slower  |
| | Ephemeral tokens | Can make tracing models complicate or impossible |
| | Consent based tracking | If there are enough people that opt out, the tracking performance declines  |
| | PKI based security | It requires a massive utilization of centralized trust chains, could create fragmentation at Root Certificate and trust levels |
| | Lower geolocation precision | Can lead to the increase in false positive and negatives during the case tracing, depending of how much lower the geolocation resolution is (1, 10, 100, 1000 meters blocks) |
| **Commercial exploitation** | Apply or adapt current privacy regulation to the information treated by the application | The existing or new regulation can hinder of totally deny the possibility of deploying the application in certain legal frameworks |
| | Audit business for personal seeking beacons | Depending of how widespread is this problem is, the audit might be fruitless |
| | Blacklist contacts (beacon adblock?) | Can be further exploited to blacklist real beacons for bad purposes, given that contact beacons are cheap to build, it can become a cat and mouse game |
| **Foreign actors** | Apply current cyber espionage rules and methods | Can leave the system open to internal mass surveillance, via back doors justified by security |
| | In country customization | Can leave the system open to internal mass surveillance, via back doors justified by security or can diminish the security if a bad job is done |
| **False information** | Punish false reports | Can lead to less real reports, can be used also a tool to punish somehow by setting a false report |
| | Multiple confirmation mechanism| Multiples copies of the information can create other vectors for attacking and leaking the information of the tool |
| | Distributed Merkle tree like approach | Could require a secondary POW or POS mechanism to maintain congruence  |
| **Attack vector**  | Use established industry tools | Commercial and legal ties to the application can make the development complex |
| | Use exclusively open source| Can make overwork necessary in order to reconstruct existing commercial modules, can fragment the development as no open governance of the application is yet established  |
| | Open security audits| Can slow down the roll out of the tool, as necessary and recommended as they are |
| **Rule enforcing tool** | Break the relation between identity and the application | Can make tracing hard or impossible |
| | Integrate mechanism to avoid or denounce inappropriate uses of the tool | The solution space is still unclear, so the mechanism might or might not be correct | 

