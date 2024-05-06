
[Database.Batchable&lt;SObject&gt;](Database.Batchable&lt;SObject&gt;)
, 
[Database.AllowsCallouts](Database.AllowsCallouts)
, 
[Schedulable](Schedulable)

## Constructors
### `global VCC_HeartbeatTemplateRunner()`
---
## Properties

### `global query` → `string`


---
## Methods
### `public static void schedule()`
### `global void execute(SchedulableContext sc)`
### `global Database start(Database batchableContext)`
### `global void execute(Database batchableContext, List<SObject> scope)`
### `global void processApiTemplate(VCC_Heartbeat_Template__c template, List<VCC_Heartbeat_Template_Parameter__c> paramList)`
### `global void recordTemplateResult(VCC_Heartbeat_Template__c template, Datetime startTime, Datetime endTime, string responseBody, Integer responseCode, string status)`
### `global static CompareResult compareResponses(string expectedResponse, string actualResponse)`
### `global static Map<string,string> jsonToFieldMap(string jsonString)`
### `private static Map<string,string> extractArrayFields(JSONParser parser, Map<string,string> fieldMap, string parentName)`
### `private static Map<string,string> extractObjectFields(JSONParser parser, Map<string,string> fieldMap, string parentName)`
### `global void notifyUsers(VCC_Heartbeat_Template__c template, VCC_Heartbeat_Template_Run__c runResult)`
### `global void finish(Database batchableContext)`
---
## Classes
### CompareResult
#### Constructors
##### `global CompareResult()`
---
#### Properties

##### `global hasAdditionalFields` → `boolean`


##### `global hasMissingFields` → `boolean`


##### `global issues` → `List&lt;string&gt;`


##### `global status` → `string`


---

---
