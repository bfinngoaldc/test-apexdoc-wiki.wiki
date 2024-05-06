### `public DAY` → `String`


### `public HOUR_24` → `String`


### `public MILISECONDS` → `String`


### `public MINUTES` → `String`


### `public MONTH` → `String`


### `public SECONDS` → `String`


### `public SERIALIZED_DATETIME` → `String`


### `public YEAR` → `String`


### `public YEAR_MONTH_DAY_HOUR_MINUTE_SECOND` → `String`


### `private privateInstance` → `VCC_DatetimeService`

`TESTVISIBLE` 

---
## Properties

### `public instance` → `VCC_DatetimeService`


---
## Methods
### `private static VCC_Stub stub()`

`TESTVISIBLE`
### `public Datetime min(Datetime dtx, Datetime dty)`
### `public Datetime max(Datetime dtx, Datetime dty)`
### `public Datetime parse(String datetimeStr)`

Use this to parse datetimes that Datetime.parse does not like

### `public Datetime parseSerializedDatetime(String datetimeStr)`

**WARNING*** IF YOU JSON.SERIALIZE A DATETIME IT IS AUTOMATICALLY CONVERTED TO GMT AND PARSING IT WILL GET YOU A GMT DATETIME

### `public Datetime parse_yyyyMMddhhmmss(String datetimeStr)`
---
