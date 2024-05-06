

**Author** : Joshua Slaugh


**Group** : Thunder Yard


**Last** modified on  : 04-05-2022


**Last** modified by  : Modifications Log Ver   Date         Author        Modification

## Methods
### `public static void validateInsert(List<NTSP_Peer_Review__c> newReviews)`

Main entry to validate only with not transformations or new data

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** Joshua Slaugh | 04-07-2022

### `private static map<id,List<NTSP_Peer_Review__c>> getCaseToReviewMap(List<NTSP_Peer_Review__c> reviewList)`

Create map with case id as the key to all child reviews

#### Returns

|Type|Description|
|---|---|
|`map<id,List<NTSP_Peer_Review__c>>`|Map<id, List<NTSP_Peer_Review__c>>()|


**Author** Joshua Slaugh | 04-07-2022

---
