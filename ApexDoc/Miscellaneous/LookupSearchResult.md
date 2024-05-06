The Lookup controller returns a List&lt;LookupSearchResult&gt; when sending search result back to Lightning


**Implemented types**

[Comparable](Comparable)

## Constructors
### `protected LookupSearchResult()`
### `public LookupSearchResult(String id, String sObjectType, String icon, String title, String subtitle)`
#### Parameters

|Param|Description|
|---|---|
|`id`|the lookup entry identifier (generally a record ID)|
|`sObjectType`|Optional - The sObject type of the selected record. This value is not used for lookup rendering. It's passed back to the selection handler in case you search on multiple object types.|
|`icon`|Optional - A qualified SLDS icon name taken from https://www.lightningdesignsystem.com/icons. It defaults to standard:default.|
|`title`|Required - The label of the lookup entry|
|`subtitle`|Optional - A subtitle that is displayed under the lookup entry label|

---
## Fields

### `protected icon` → `String`


### `protected id` → `String`


### `protected sObjectType` → `String`


### `protected subtitle` → `String`


### `protected title` → `String`


---
## Methods
### `public String getId()`

`AURAENABLED`
### `public String getSObjectType()`

`AURAENABLED`
### `public String getIcon()`

`AURAENABLED`
### `public String getTitle()`

`AURAENABLED`
### `public String getSubtitle()`

`AURAENABLED`
### `public Integer compareTo(Object compareTo)`

Allow to sort search results based on title

---
