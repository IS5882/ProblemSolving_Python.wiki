# Publishing GEIGER Indicator Values


There are **3 types** of GEIGER indicator scores available, for each type a set of Recommendations will be available

- **Enterprise (MSE) Score:** represents the score of the whole Enterprise
- **User Score:** represents the score of the current user
- **Device Score:** represents the score of the current device

## Scores

Each of the aforementioned score types is stored in a single node under it's respective node path. The following information is included in each node:
(Examples provided below)

- Total score (either total Enterprise Score, total User Score or total Device Score )
- Several Key, Value pairs, representing the score of each threat. 
    - Key =  Threat_UUID
    - Value = the score of the threat
- Description for every node is provided

 Only for the 'Enterprise Score', the node visibility is set to TLP: 'AMBER' (or) 'GREEN'; The following additional information (Key-Value pairs) is included in 'Enterprise Score' node only  
 - Profile of the enterprise: UUID of enterprise profile    
 -  Location: location_UUID of the enterprise
 - Sector: business type of enterprise (Sector might be included in the profile of the enterprise)
 - Description of this node will clearly explain the information being shared

```
:Enterprise:fd7448fc-0795-44a9-8ec6-fdcba9520c20:data:GeigerScoreMSE{ "GEIGER_Score"=["40"], "threat1_UUID"=["10"], "threat2_UUID"=["5"],
 "threatN_UUID"=["5"], "Profile"=["69f753ac-80f4-11eb-8dcd-0242ac130003"], 
"Location"=["e45128bb-accc-4cca-ff13-aa4b6bf81a4"], "Sector"=["Example"] }
```

```
:User:fd7448fc-0795-44a9-8ec6-fdcba9520c20:data:GeigerScoreUser{ "GEIGER_Score"=["30"], "threat1_UUID"=["10"],
 "threat2_UUID"=["5"], "threatN_UUID"=["5"]}
```

```
:Device:fd7448fc-0795-44a9-8ec6-fdcba9520c20:data:GeigerScoreDevice{ "GEIGER_Score"=["10"], "threat1_UUID"=["10"],
 "threat2_UUID"=["5"], "threatN_UUID"=["5"]} 
```

Where ```fd7448fc-0795-44a9-8ec6-fdcba9520c20``` is GEIGER Indicator UUID

## Recommendations

For each GEIGER score, a set of recommendations is provided for each threat. (i.e: one node for each threat). The node is stored in it's respective place, and identified by threat_UUID. (Examples provided below)

The following information is included in each node
- Several Key, Value pairs, representing the recommendation and its rank, where : 
    - Key =  Threat_UUID
    - Value = the score of the threat
- Description

