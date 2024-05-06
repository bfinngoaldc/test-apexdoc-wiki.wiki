
Vdif Note Parser for translating data to note format


**Implemented types**

[VCC_NoteParser.Receiver](VCC_NoteParser.Receiver)


**Author** Liberty


**Since** 01/08/2024


**Group** VAHC

## Constructors
### `private VCC_VdifNoteParser()`

`TESTVISIBLE`
### `public VCC_VdifNoteParser(SObject noteSObject)`

constructor with Note object as argument

#### Parameters

|Param|Description|
|---|---|
|`noteSObject`||

---
## Fields

### `private FIELD_TEMPLATE` → `String`


### `private MAX_CHARS_PER_LINE` → `Integer`


### `private MAX_LINES_PER_PAGE` → `Integer`


### `private MAX_TEXT_SIZE_IN_BYTES` → `Integer`


### `private NEW_LINE_CHAR_CODE` → `Integer`


### `private SPACE_CHAR_CODE` → `Integer`


### `private pages` → `List<VCC_NotePage>`

`TESTVISIBLE` 

---
## Properties

### `private currentLine` → `VCC_NoteLine`


### `private currentPage` → `VCC_NotePage`

`TESTVISIBLE` 

### `private includeSpaces` → `Boolean`


### `private noteParser` → `VCC_NoteParser`


### `private sectionState` → `VCC_SectionState`


---
## Methods
### `public String parse(List<Metadata.LayoutSection> layoutSectionList, List<VCC_Progress_Note_Custom_Section__mdt> customSectionList)`

Method that starts the parsing process.

#### Parameters

|Param|Description|
|---|---|
|`layoutSectionList`|List of Metadata.LayoutSection|
|`customSectionList`|List of VCC_Progress_Note_Custom_Section__mdt|

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public String parse(List<Metadata.LayoutSection> layoutSectionList, List<VCC_Progress_Note_Custom_Section__mdt> customSectionList, Boolean includeSpaces)`

Overloaded method with added parameter.

#### Parameters

|Param|Description|
|---|---|
|`layoutSectionList`|List of Metadata.LayoutSection|
|`customSectionList`|List of VCC_Progress_Note_Custom_Section__mdt|
|`includeSpaces`|Boolean flag indicating to this parser that empty layout items are to be interpreted as new lines|

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public void onSection(Object section)`

Required by the VCC_NoteParser.Receiver interface. This is called every time a `Metadata.LayoutSection` or `VCC_Progress_Note_Custom_Section__mdt` is 'parsed'.

#### Parameters

|Param|Description|
|---|---|
|`section`|a `Metadata.LayoutSection` or `VCC_Progress_Note_Custom_Section__mdt`|

### `private void parseCustomSection(VCC_Progress_Note_Custom_Section__mdt customSection)`

Parses custom section.

#### Parameters

|Param|Description|
|---|---|
|`customSection`|The custom section to parse.|

### `public void onLayoutItem(Metadata layoutItem)`

Required by the VCC_NoteParser. Called for each LayoutItem in a Metadata.LayoutSection in tab order.

#### Parameters

|Param|Description|
|---|---|
|`layoutItem`|a `Metadata.LayoutItem`|

### `public void onCharacter(VCC_NoteParser stringParsingContext)`

Required by the VCC_NoteParser. Called for each character that is read through the parser.

#### Parameters

|Param|Description|
|---|---|
|`stringParsingContext`|a `VCC_NoteParser.StringParsingContext`|

### `private VCC_NotePage newPage()`

`TESTVISIBLE`

creates a new page

#### Returns

|Type|Description|
|---|---|
|`VCC_NotePage`|the new page|

### `private string getText()`

`TESTVISIBLE`

converts NotePages and NoteLines into text for Vdif/VistA

#### Returns

|Type|Description|
|---|---|
|`string`|`string`|

### `private String getFieldString(String fieldName)`

Given a field name, pulls the value from sobject and places it into a string to parse.

#### Parameters

|Param|Description|
|---|---|
|`fieldName`|name of the field|

#### Returns

|Type|Description|
|---|---|
|`String`|returns the string for parsing|

### `private String generateFieldString(DescribeFieldResult fieldDescribe, Object value)`

generateFieldString uses String.format to generate a string with field name and value

#### Parameters

|Param|Description|
|---|---|
|`fieldDescribe`|the DescribeFieldResult for the desired field|
|`value`|the value to be printed with the field name|

#### Returns

|Type|Description|
|---|---|
|`String`|String|

---
## Classes
### VCC_NoteLine

`TESTVISIBLE`

Represents a line in a progress note page. Contains logic for adding characters to the line.

#### Fields

##### `private characterCodeList` → `List&lt;Integer&gt;`

`TESTVISIBLE` 

##### `private spaceIndicies` → `List&lt;Integer&gt;`


List of locations of space characters in charCodeList

---
#### Methods
##### `public Boolean addCharacterCode(Integer characterCode)`

Adds character to characterCodeList if the maximum line length has not been reached.

###### Parameters

|Param|Description|
|---|---|
|`characterCode`|integer representation of character code|

###### Returns

|Type|Description|
|---|---|
|`Boolean`|Returns `true` if character was successfully added. `false` otherwise.|

##### `private Boolean isMaximumLength()`

Is this line maximum length?

###### Returns

|Type|Description|
|---|---|
|`Boolean`|Returns `true` if the line is max length and `false` otherwise.|

##### `private Boolean containsSpaces()`

Does this line contain spaces?

###### Returns

|Type|Description|
|---|---|
|`Boolean`|Returns `true` if the line contains a space and `false` otherwise.|

##### `public Boolean doBreakWord()`

indicates if a word should be broken

###### Returns

|Type|Description|
|---|---|
|`Boolean`|`Boolean` true if yes, `Boolean` false if no|

##### `public List&lt;Integer&gt; removePartialWord()`

Removes the character at the end of the line until a space character is reached.

###### Returns

|Type|Description|
|---|---|
|`List&lt;Integer&gt;`|List&lt;Integer&gt; containing the partial word character codes|

##### `public override String toString()`

overridden toString method

###### Returns

|Type|Description|
|---|---|
|`String`|this line but a `String`|

---

### VCC_NotePage

`TESTVISIBLE`

Represents a progress note page, contains logic for adding a line to the page.

#### Fields

##### `private lines` → `List&lt;VCC_NoteLine&gt;`

`TESTVISIBLE` 

---
#### Properties

##### `public currentLine` → `VCC_NoteLine`


get current line

---
#### Methods
##### `public Boolean hasMaximumLines()`

does this page have the max number of lines

###### Returns

|Type|Description|
|---|---|
|`Boolean`|`true` if the page has max number of lines, `false` otherwise|

##### `public Boolean newLine()`

adds new line to page

###### Returns

|Type|Description|
|---|---|
|`Boolean`|returns `true` if successful, false otherwise|

##### `public override String toString()`

overridden toString method

###### Returns

|Type|Description|
|---|---|
|`String`|this page and it's line but as a `String`|

---

### VCC_SectionState

`TESTVISIBLE`

Holds information about the current section.

#### Constructors
##### `public VCC_SectionState(Metadata layoutSection)`

Constructor for Metadata.LayoutSection

###### Parameters

|Param|Description|
|---|---|
|`layoutSection`|the layout section|

##### `public VCC_SectionState(VCC_Progress_Note_Custom_Section__mdt customSection)`

Constructor for VCC_Progress_Note_Custom_Section__mdt

###### Parameters

|Param|Description|
|---|---|
|`customSection`|the custom section|

---
#### Properties

##### `public hasPrintedName` → `Boolean`


getter and setter

##### `public sectionName` → `String`


getter and setter

##### `public shouldPrintName` → `Boolean`


getter and setter

---

### VCC_VdifNoteParserException

An exception class


**Inheritance**

VCC_VdifNoteParserException


---
