### `public static LayoutInfo getLayoutInfo(Metadata layout, LayoutInfoOptions options)`
### `public static LayoutInfo getLayoutInfo(Metadata layout, Set<String> sectionsToExclude)`
### `public static LayoutInfo getLayoutInfo(Metadata layout)`
### `public static Map<String,String> getRelationshipFields(LayoutInfo layoutInfo, SObjectType sObjectType)`
### `public static Set<String> getMissingFields(SObject originalSObject, LayoutInfo layoutInfo)`
#### Parameters

|Param|Description|
|---|---|
|`originalSObject`|the sObject whose missings fields will be returned.|
|`layoutInfo`|`VCC_LayoutService.LayoutInfo` info of page layout whose fields you need data for|

#### Returns

|Type|Description|
|---|---|
|`Set<String>`|`Set<String>` of fields that are missing from originalSObject|

---
## Classes
### LayoutInfo
#### Constructors
##### `public LayoutInfo(Metadata layout, LayoutInfoOptions options)`
##### `public LayoutInfo(Metadata layout)`
---
#### Fields

##### `public fieldSet` → `Set&lt;String&gt;`


##### `public sectionHashList` → `List&lt;String&gt;`


##### `public sectionHashToSectionMap` → `Map&lt;String,Metadata.LayoutSection&gt;`


The keys in this map are: layoutSection.label + layoutSection.hashCode() I use hash codes because Metadata.LayoutSection does not have a unique key. It's worth noting that it is possible for two different strings to generate the same hashcode..albeit very rare. Even more rare considering that a given field can only be in one LayoutSection.

---
#### Methods
##### `private void parseLayout(Metadata layout, Set&lt;String&gt; sectionsToExclude)`

generates the hash map

##### `private String generateHash(Metadata layoutSection)`
---

### LayoutInfoOptions
#### Constructors
##### `public LayoutInfoOptions()`
---
#### Properties

##### `public excludeSections` → `Set&lt;String&gt;`


---

---
