

**Author** Liberty


**Date** 12/8/2021

## Constructors
### `public VCC_MedicationsData()`
---
## Properties

### `public sites` → `List<VCC_Site>`


---
## Classes
### VCC_CodeNameType
#### Properties

##### `public code` → `String`


##### `public name` → `String`


---

### VCC_CodeNameVuidType
#### Properties

##### `public code` → `String`


##### `public name` → `String`


##### `public vuid` → `String`


---

### VCC_ContentType
#### Properties

##### `public content` → `String`


---

### VCC_Dose
#### Properties

##### `public dose` → `String`


##### `public doseStart` → `String`


##### `public doseStop` → `String`


##### `public noun` → `String`


##### `public route` → `String`


##### `public schedule` → `String`


##### `public units` → `String`


##### `public unitsPerDose` → `String`


---

### VCC_Doses
#### Constructors
##### `public VCC_Doses()`
---
#### Properties

##### `public dose` → `List&lt;VCC_Dose&gt;`


---

### VCC_Fill
#### Properties

##### `public fillDate` → `String`


##### `public fillDaysSupply` → `String`


##### `public fillQuantity` → `String`


##### `public fillRouting` → `String`


---

### VCC_Fills
#### Constructors
##### `public VCC_Fills()`
---
#### Properties

##### `public fill` → `List&lt;VCC_Fill&gt;`


---

### VCC_Med
#### Constructors
##### `public VCC_Med()`
---
#### Properties

##### `public currentProvider` → `VCC_Provider`


##### `public daysSupply` → `VCC_ValueType`


##### `public doses` → `VCC_Doses`


##### `public expires` → `VCC_ValueType`


##### `public facility` → `VCC_CodeNameType`


##### `public fillCost` → `VCC_ValueType`


##### `public fills` → `VCC_Fills`


##### `public fillsAllowed` → `VCC_ValueType`


##### `public fillsRemaining` → `VCC_ValueType`


##### `public form` → `VCC_ValueType`


##### `public id` → `VCC_ValueType`


##### `public lastFilled` → `VCC_ValueType`


##### `public location` → `VCC_CodeNameType`


##### `public medID` → `VCC_ValueType`


##### `public name` → `VCC_ValueType`


##### `public orderID` → `VCC_ValueType`


##### `public ordered` → `VCC_ValueType`


##### `public orderingProvider` → `VCC_Provider`


##### `public pharmacist` → `VCC_CodeNameType`


##### `public prescription` → `VCC_ValueType`


##### `public products` → `VCC_Products`


##### `public quantity` → `VCC_ValueType`


##### `public routing` → `VCC_ValueType`


##### `public sig` → `VCC_ContentType`


##### `public start` → `VCC_ValueType`


##### `public status` → `VCC_ValueType`


##### `public stop` → `VCC_ValueType`


##### `public type` → `VCC_ValueType`


##### `public vaStatus` → `VCC_ValueType`


##### `public vaType` → `VCC_ValueType`


---

### VCC_Meds
#### Constructors
##### `public VCC_Meds()`
---
#### Properties

##### `public med` → `List&lt;VCC_Med&gt;`


##### `public timeZone` → `String`


##### `public total` → `String`


##### `public version` → `String`


---

### VCC_Product
#### Constructors
##### `public VCC_Product()`
---
#### Properties

##### `public code` → `String`


##### `public concentration` → `String`


##### `public name` → `String`


##### `public role` → `String`


##### `public vaGeneric` → `VCC_CodeNameVuidType`


##### `public vaProduct` → `VCC_CodeNameVuidType`


##### `public x_class` → `VCC_CodeNameVuidType`


---

### VCC_Products
#### Constructors
##### `public VCC_Products()`
---
#### Properties

##### `public product` → `List&lt;VCC_Product&gt;`


---

### VCC_Provider
#### Properties

##### `public content` → `String`


##### `public email` → `String`


##### `public service` → `String`


##### `public vuid` → `String`


---

### VCC_Results
#### Constructors
##### `public VCC_Results()`
---
#### Properties

##### `public meds` → `VCC_Meds`


---

### VCC_Site
#### Constructors
##### `public VCC_Site()`
---
#### Properties

##### `public results` → `VCC_Results`


---

### VCC_ValueType
#### Properties

##### `public value` → `String`


---

---
