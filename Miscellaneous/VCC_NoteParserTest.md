## Fields

### `private username` → `String`


---
## Methods
### `public static void makeData()`

`TESTSETUP`

test method

### `public static User getTestUser()`

test method

#### Returns

|Type|Description|
|---|---|
|`User`|A test user|

### `private static void parseTestOneColumn()`

`ISTEST`
### `private static void parseTestTwoColumnTopBottom()`

`ISTEST`
### `private static void parseTestTwoColumnLeftRight()`

`ISTEST`
### `private static void parseStringTest()`

`ISTEST`
### `private static void noteParserFullTest()`

`ISTEST`
### `private static void getValueFromSObjectTest()`

`ISTEST`
---
## Classes
### VCC_NoteParserTestReciever

test class implementing the receiver


**Implemented types**

[VCC_NoteParser.Receiver](VCC_NoteParser.Receiver)

#### Fields

##### `private characterCodeList` → `List&lt;Integer&gt;`


##### `public onCharacterCalled` → `Boolean`


##### `public onLayoutItemCalled` → `Boolean`


##### `public onSectionCalled` → `Boolean`


---
#### Methods
##### `public String getString()`

initializes the string variable

###### Returns

|Type|Description|
|---|---|
|`String`|String|

##### `public void onCharacter(VCC_NoteParser stringParsingContext)`

marks character called value

##### `public void onSection(Object section)`

marks onsectioncalled value

##### `public void onLayoutItem(Metadata layoutItem)`

marks onlayoutItemCalled value

---

---
