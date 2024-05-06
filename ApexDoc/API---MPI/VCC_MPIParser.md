
Wrapper class that parses JSON data returned from MPI callout.


**Author** Sal Carrera


**Since** 6/30/2021


**Group** API - MPI

## Constructors
### `public VCC_MPIParser()`
---
## Properties

### `public isFacilityAccessPopup` → `Boolean`


### `public isShowOwnPatientRecordPopup` → `Boolean`


### `public isShowSensitivePatientPopup` → `Boolean`


### `public isShowVerifyPatientPopup` → `Boolean`


### `public vets` → `List<VetDetails>`


### `public vetsV1` → `List<VetDetails>`


### `public vetsV3` → `List<VetDetails>`


---
## Classes
### Address
#### Properties

##### `public addressTypeCode` → `String`


##### `public city` → `String`


##### `public country` → `String`


##### `public postalCode` → `String`


##### `public state` → `String`


##### `public streetAddress` → `String`


##### `public streetAddress2` → `String`


##### `public streetAddress3` → `String`


---

### CorrelatedID
#### Properties

##### `public idStatus` → `String`


##### `public idType` → `String`


##### `public longId` → `String`


##### `public shortId` → `String`


---

### County
#### Properties

##### `public countyCode` → `String`


##### `public countyName` → `String`


---

### EE
#### Constructors
##### `public EE()`
---
#### Properties

##### `public eeExtendedResponse` → `EEExtendedResponse`


##### `public eeVeteranStatus` → `String`


##### `public eligibleForMedicaid` → `String`


##### `public monetaryBenefits` → `List&lt;EEMonetaryBenefit&gt;`


##### `public priorityGroup` → `String`


##### `public ratedDisabilities` → `List&lt;EERatedDisability&gt;`


##### `public serviceBranches` → `List&lt;EEServiceBranch&gt;`


##### `public serviceConnectedPercentage` → `String`


---

### EEAssociation
#### Constructors
##### `public EEAssociation()`
---
#### Properties

##### `public address` → `EEAssociationAddress`


##### `public alternatePhone` → `String`


##### `public contactType` → `String`


##### `public familyName` → `String`


##### `public givenName` → `String`


##### `public lastUpdateDate` → `String`


##### `public middleName` → `String`


##### `public organizationName` → `String`


##### `public prefix` → `String`


##### `public primaryPhone` → `String`


##### `public relationship` → `String`


##### `public suffix` → `String`


---

### EEAssociationAddress
#### Properties

##### `public city` → `String`


##### `public country` → `String`


##### `public county` → `String`


##### `public line1` → `String`


##### `public line2` → `String`


##### `public line3` → `String`


##### `public postalCode` → `String`


##### `public state` → `String`


##### `public zipCode` → `String`


##### `public zipPlus4` → `String`


---

### EEDemographics
#### Constructors
##### `public EEDemographics()`
---
#### Properties

##### `public assignmentDate` → `String`


##### `public preferredFacilities` → `List&lt;EEDemographicsPreferredFacility&gt;`


##### `public preferredFacility` → `String`


##### `public unassignmentDate` → `String`


---

### EEDemographicsPreferredFacility
#### Properties

##### `public assignmentDate` → `String`


##### `public preferredFacility` → `String`


##### `public unassignmentDate` → `String`


---

### EEEligibilities
#### Properties

##### `public eligibilityReportDate` → `String`


##### `public indicator` → `String`


##### `public type` → `String`


---

### EEEligibilityVerification
#### Properties

##### `public eligibilityStatus` → `String`


##### `public eligibilityStatusDate` → `String`


##### `public verificationMethod` → `String`


---

### EEEnrollmentDetermination
#### Constructors
##### `public EEEnrollmentDetermination()`
---
#### Properties

##### `public effectiveDate` → `String`


##### `public eligibleForMedicaid` → `String`


##### `public endDate` → `String`


##### `public enrollmentCategoryName` → `String`


##### `public enrollmentDate` → `String`


##### `public enrollmentStatus` → `String`


##### `public monetaryBenefits` → `List&lt;EEMonetaryBenefit&gt;`


##### `public otherEligibilities` → `List&lt;EEEligibilities&gt;`


##### `public primaryEligibility` → `EEEligibilities`


##### `public priorityGroup` → `String`


##### `public prioritySubGroup` → `String`


##### `public secondaryEligibilities` → `List&lt;EEEligibilities&gt;`


##### `public serviceConnectionAward` → `EEServiceConnectionAward`


##### `public veteran` → `String`


---

### EEExtendedResponse
#### Constructors
##### `public EEExtendedResponse()`
---
#### Properties

##### `public associations` → `List&lt;EEAssociation&gt;`


##### `public demographics` → `EEDemographics`


##### `public eligibilityVerification` → `EEEligibilityVerification`


##### `public enrollmentDetermination` → `EEEnrollmentDetermination`


##### `public healthBenefitPlans` → `List&lt;EEHealthBenefitPlan&gt;`


##### `public insuranceList` → `List&lt;EEInsurance&gt;`


##### `public person` → `EEPerson`


##### `public relations` → `List&lt;EERelation&gt;`


---

### EEHealthBenefitPlan
#### Properties

##### `public coverageCode` → `String`


##### `public description` → `String`


##### `public effectiveDate` → `String`


##### `public planCode` → `String`


##### `public planName` → `String`


---

### EEInsurance
#### Constructors
##### `public EEInsurance()`
---
#### Properties

##### `public companyName` → `String`


##### `public enrolledInPartA` → `Boolean`


##### `public enrolledInPartB` → `Boolean`


##### `public groupName` → `String`


##### `public groupNumber` → `String`


##### `public insuranceAddress` → `EEInsuranceAddress`


##### `public insuranceMappingTypeName` → `String`


##### `public insurancePhone` → `List&lt;EEInsurancePhone&gt;`


##### `public insuranceSiteUploadStatus` → `String`


##### `public insuredRelationship` → `String`


##### `public lastEditedDate` → `String`


##### `public partAEffectiveDate` → `String`


##### `public partBEffectiveDate` → `String`


##### `public planType` → `String`


##### `public policyEffectiveDate` → `String`


##### `public policyExpirationDate` → `String`


##### `public policyHolderName` → `String`


##### `public policyNumber` → `String`


##### `public preadmitCertification` → `String`


##### `public reasonInsuranceNotUploaded` → `String`


##### `public subscriber` → `String`


---

### EEInsuranceAddress
#### Constructors
##### `public EEInsuranceAddress()`
---
#### Properties

##### `public addressChangeDateTime` → `String`


##### `public addressChangeEffectiveDate` → `String`


##### `public addressChangeSite` → `String`


##### `public addressChangeSource` → `String`


##### `public addressTypeCode` → `String`


##### `public badAddressReason` → `String`


##### `public city` → `String`


##### `public confidentialAddressCategories` → `List&lt;String&gt;`


##### `public contactMethodReportDate` → `String`


##### `public contactMethodType` → `String`


##### `public country` → `String`


##### `public county` → `String`


##### `public endDate` → `String`


##### `public line1` → `String`


##### `public line2` → `String`


##### `public line3` → `String`


##### `public phoneNumber` → `String`


##### `public postalCode` → `String`


##### `public provinceCode` → `String`


##### `public state` → `String`


##### `public zipCode` → `String`


##### `public zipPlus4` → `String`


##### `public zipcodeDup` → `String`


---

### EEInsurancePhone
#### Properties

##### `public phoneNumber` → `String`


##### `public phoneNumberReportDate` → `String`


##### `public type` → `String`


---

### EEMonetaryBenefit
#### Properties

##### `public monetaryBenefitIndicator` → `String`


##### `public monetaryBenefitReportDate` → `String`


##### `public monetaryBenefitType` → `String`


---

### EEPerson
#### Constructors
##### `public EEPerson()`
---
#### Properties

##### `public otherNames` → `List&lt;String&gt;`


##### `public ssaVerificationStatus` → `String`


##### `public ssaverificationDate` → `String`


##### `public vamcData` → `List&lt;EEVAMCData&gt;`


---

### EERatedDisability
#### Properties

##### `public diagnosticExtremity` → `String`


##### `public disability` → `String`


##### `public disabilityCode` → `String`


##### `public originalEffectiveRatingDate` → `String`


##### `public percentage` → `String`


##### `public ratingDate` → `String`


##### `public recordModifiedDate` → `String`


##### `public serviceConnected` → `String`


---

### EERelation
#### Constructors
##### `public EERelation()`
---
#### Properties

##### `public dob` → `String`


##### `public endDate` → `String`


##### `public familyName` → `String`


##### `public gender` → `String`


##### `public givenName` → `String`


##### `public middleName` → `String`


##### `public relationship` → `String`


##### `public ssns` → `List&lt;EESSN&gt;`


##### `public startDate` → `String`


---

### EESSN
#### Properties

##### `public pseudoSsnReason` → `String`


##### `public sourceOfChange` → `String`


##### `public ssaMessage` → `String`


##### `public ssaReceivedDate` → `String`


##### `public ssaSentDate` → `String`


##### `public ssaVerificationDate` → `String`


##### `public ssaVerificationStatus` → `String`


##### `public ssnText` → `String`


##### `public type` → `String`


---

### EEServiceBranch
#### Properties

##### `public dischargeType` → `String`


##### `public location` → `String`


##### `public serviceBranch` → `String`


##### `public serviceEntryDate` → `String`


##### `public serviceExitDate` → `String`


##### `public serviceNumber` → `String`


##### `public servicePeriod` → `String`


---

### EEServiceConnectionAward
#### Properties

##### `public awardDate` → `String`


##### `public combinedServiceConnectedPercentageEffectiveDate` → `String`


##### `public permanentAndTotal` → `String`


##### `public permanentAndTotalEffectiveDate` → `String`


##### `public scReportDate` → `String`


##### `public serviceConnectedIndicator` → `String`


##### `public serviceConnectedPercentage` → `String`


##### `public unemployable` → `String`


---

### EEVAMCData
#### Properties

##### `public dfnNumber` → `String`


##### `public facilityNumber` → `String`


##### `public lastVisitDate` → `String`


##### `public vamcReportDate` → `String`


---

### MVI
#### Constructors
##### `public MVI()`
---
#### Properties

##### `public address` → `Address`


##### `public brlsFilenumber` → `String`


##### `public cityOfBirth` → `String`


##### `public corpId` → `String`


##### `public correlatedIds` → `List&lt;CorrelatedID&gt;`


##### `public dob` → `String`


##### `public dod` → `String`


##### `public edipi` → `String`


##### `public firstName` → `String`


##### `public gender` → `String`


##### `public icn` → `String`


##### `public lastName` → `String`


##### `public medicalCenterFacilities` → `List&lt;MedicalCenterFacility&gt;`


##### `public middleName` → `String`


##### `public mothersMaidenName` → `String`


##### `public mviIipt` → `String`


##### `public mviToken` → `String`


##### `public personType` → `String`


##### `public phoneNumber` → `List&lt;PhoneNumber&gt;`


##### `public prefixName` → `String`


##### `public queryMatchObservation` → `String`


##### `public relationships` → `List&lt;Relationship&gt;`


##### `public salesforceId` → `String`


##### `public ssn` → `String`


##### `public stateOfBirth` → `String`


##### `public suffixName` → `String`


##### `public vet360Id` → `String`


---

### MedicalCenterFacility
#### Properties

##### `public facilityId` → `String`


##### `public facilityName` → `String`


##### `public personId` → `String`


---

### PhoneNumber
#### Properties

##### `public use` → `String`


##### `public value` → `String`


---

### Relationship
#### Properties

##### `public direction` → `String`


##### `public displayName` → `String`


##### `public effectiveTime` → `String`


##### `public icn` → `String`


##### `public name` → `String`


##### `public relationshipType` → `String`


##### `public statusCode` → `String`


---

### VAProfile
#### Constructors
##### `public VAProfile()`
---
#### Properties

##### `public addresses` → `List&lt;VAProfileAddress&gt;`


##### `public createDate` → `String`


##### `public emails` → `List&lt;VAProfileEmail&gt;`


##### `public sourceDate` → `String`


##### `public sourceSystem` → `String`


##### `public telephones` → `List&lt;VAProfileTelephone&gt;`


##### `public txAuditId` → `String`


##### `public updateDate` → `String`


##### `public vet360Id` → `Integer`


---

### VAProfileAddress
#### Constructors
##### `public VAProfileAddress()`
---
#### Properties

##### `public addressId` → `Integer`


##### `public addressLine1` → `String`


##### `public addressLine2` → `String`


##### `public addressLine3` → `String`


##### `public addressPurposeOfUse` → `String`


##### `public addressType` → `String`


##### `public badAddress` → `Boolean`


##### `public cityName` → `String`


##### `public confidenceScore` → `String`


##### `public confirmationDate` → `String`


##### `public countryCodeFips` → `String`


##### `public countryCodeIso2` → `String`


##### `public countryCodeIso3` → `String`


##### `public countryName` → `String`


##### `public county` → `County`


##### `public createDate` → `String`


##### `public effectiveEndDate` → `String`


##### `public effectiveStartDate` → `String`


##### `public geocodeDate` → `String`


##### `public geocodePrecision` → `String`


##### `public intPostalCode` → `String`


##### `public latitude` → `String`


##### `public longitude` → `String`


##### `public originatingSourceSystem` → `String`


##### `public overrideIndicator` → `Boolean`


##### `public provinceName` → `String`


##### `public sourceDate` → `String`


##### `public sourceSystem` → `String`


##### `public sourceSystemUser` → `String`


##### `public stateCode` → `String`


##### `public txAuditId` → `String`


##### `public updateDate` → `String`


##### `public validationKey` → `Integer`


##### `public vet360Id` → `Integer`


##### `public zipCode4` → `String`


##### `public zipCode5` → `String`


---

### VAProfileContact
#### Constructors
##### `public VAProfileContact()`
---
#### Properties

##### `public addresses` → `List&lt;VAProfileAddress&gt;`


##### `public createDate` → `String`


##### `public emails` → `List&lt;VAProfileEmail&gt;`


##### `public originatingSourceSystem` → `String`


##### `public permissions` → `List&lt;VAProfilePermissions&gt;`


##### `public sourceDate` → `String`


##### `public sourceSystem` → `String`


##### `public sourceSystemUser` → `String`


##### `public telephones` → `List&lt;VAProfileTelephone&gt;`


##### `public txAuditId` → `String`


##### `public updateDate` → `String`


##### `public vet360Id` → `Integer`


---

### VAProfileEmail
#### Constructors
##### `public VAProfileEmail()`
---
#### Properties

##### `public createDate` → `String`


##### `public effectiveEndDate` → `String`


##### `public effectiveStartDate` → `String`


##### `public emailAddressText` → `String`


##### `public emailId` → `Integer`


##### `public emailPermInd` → `Boolean`


##### `public emailStatusCode` → `String`


##### `public originatingSourceSystem` → `String`


##### `public sourceDate` → `String`


##### `public sourceSystem` → `String`


##### `public sourceSystemUser` → `String`


##### `public txAuditId` → `String`


##### `public updateDate` → `String`


##### `public vet360Id` → `Integer`


---

### VAProfileIdentity
#### Constructors
##### `public VAProfileIdentity()`
---
#### Properties

##### `public sensitivityInformation` → `VaProfileSensitivityInformation`


---

### VAProfilePermissions
#### Constructors
##### `public VAProfilePermissions()`
---
#### Properties

##### `public confirmationDate` → `String`


##### `public createDate` → `String`


##### `public effectiveEndDate` → `String`


##### `public effectiveStartDate` → `String`


##### `public originatingSourceSystem` → `String`


##### `public permissionId` → `Integer`


##### `public permissionType` → `String`


##### `public permissionValue` → `Boolean`


##### `public sourceDate` → `String`


##### `public sourceSystem` → `String`


##### `public sourceSystemUser` → `String`


##### `public txAuditId` → `String`


##### `public updateDate` → `String`


##### `public vet360Id` → `Integer`


---

### VAProfilePersonAttributes
#### Constructors
##### `public VAProfilePersonAttributes()`
---
#### Properties

##### `public activePrescriptionBio` → `VaProfileActivePrescriptionBio`


##### `public fiduciaryInformation` → `VaProfileFiduciaryInformation`


##### `public financialFraudInformation` → `VaProfileFinancialFraudInformation`


---

### VAProfileTelephone
#### Constructors
##### `public VAProfileTelephone()`
---
#### Properties

##### `public areaCode` → `String`


##### `public confirmationDate` → `String`


##### `public connectionStatusCode` → `String`


##### `public countryCode` → `String`


##### `public createDate` → `String`


##### `public effectiveEndDate` → `String`


##### `public effectiveStartDate` → `String`


##### `public internationalIndicator` → `Boolean`


##### `public originatingSourceSystem` → `String`


##### `public phoneNumber` → `String`


##### `public phoneNumberExt` → `String`


##### `public phoneType` → `String`


##### `public sourceDate` → `String`


##### `public sourceSystem` → `String`


##### `public sourceSystemUser` → `String`


##### `public telephoneId` → `Integer`


##### `public textMessageCapableInd` → `Boolean`


##### `public textMessagePermInd` → `Boolean`


##### `public ttyInd` → `Boolean`


##### `public txAuditId` → `String`


##### `public updateDate` → `String`


##### `public vet360Id` → `String`


##### `public voiceMailAcceptableInd` → `Boolean`


---

### VaProfileActivePrescriptionBio
#### Constructors
##### `public VaProfileActivePrescriptionBio()`
---
#### Properties

##### `public activePrescriptionIndicator` → `Boolean`


---

### VaProfileAssociatedPersonRead
#### Fields

##### `public addressLine1` → `string`


##### `public addressLine2` → `string`


##### `public addressLine3` → `string`


##### `public alternatePhone` → `string`


##### `public city` → `string`


##### `public contactType` → `string`


##### `public country` → `string`


##### `public county` → `string`


##### `public familyName` → `string`


##### `public givenName` → `string`


##### `public middleName` → `string`


##### `public postalCode` → `string`


##### `public prefix` → `string`


##### `public primaryPhone` → `string`


##### `public provinceCode` → `string`


##### `public relationship` → `string`


##### `public sourceDate` → `string`


##### `public state` → `string`


##### `public suffix` → `string`


##### `public updateDate` → `string`


##### `public zipCode` → `string`


##### `public zipPlus4` → `string`


---

### VaProfileFiduciaryInformation
#### Constructors
##### `public VaProfileFiduciaryInformation()`
---
#### Properties

##### `public fiduciaryIndicator` → `Boolean`


---

### VaProfileFinancialFraudInformation
#### Constructors
##### `public VaProfileFinancialFraudInformation()`
---
#### Properties

##### `public financialFraudIndicator` → `Boolean`


---

### VaProfileSensitivityInformation
#### Constructors
##### `public VaProfileSensitivityInformation()`
---
#### Properties

##### `public sensitivityFlag` → `Boolean`


---

### VaProfileV1

codescan fix

#### Constructors
##### `public VaProfileV1()`

codescan fix

---
#### Properties

##### `public vaProfileAssociatedPersons` → `List&lt;VaProfileAssociatedPersonRead&gt;`


##### `public vaProfileContactInfo` → `VAProfileContact`


##### `public vaProfileIdentity` → `VAProfileIdentity`


##### `public vaProfilePersonAttributes` → `VAProfilePersonAttributes`


---

### VaProfileV2

codescan fix

#### Constructors
##### `public VaProfileV2()`

codescan fix

---
#### Properties

##### `public vaProfileAssociatedPersons` → `List&lt;VaProfileAssociatedPersonRead&gt;`


##### `public vaProfileContactInfo` → `VAProfileContact`


##### `public vaProfileIdentity` → `VAProfileIdentity`


##### `public vaProfilePersonAttributes` → `VAProfilePersonAttributes`


---

### VetDetails

BGS is not currently being used
public class BGS{
public List&lt;POA&gt; poas;
public RatingInfo ratingInfo;
public List&lt;Fiduciary&gt; fiduciaries;
}
public class POA{
public String legacyPoaCd;
public String name;
public String orgTypeName;
public String participantId;
}
public class RatingInfo{
public Boolean requiresAidAndAttendance;
public Boolean housebound;
public List&lt;SpecialMonthlyCompensation&gt; specialMonthlyCompensation;
}
public class SpecialMonthlyCompensation{
public String antmclTc;
public String antmclTn;
public String beginDateTime;
public String convBeginDateTime;
public String convEndDateTime;
public String disabilityPayTc;
public String disabilityPayTn;
public String effectiveDateTimeOverrideTc;
public String effectiveDateTimeOverrideTn;
public String endDateTime;
public String endDateTimeOverrideActionInd;
public String endDateTimeOverrideTc;
public String endDateTimeOverrideTn;
public String hospitalSmcTc;
public String hospitalSmcTn;
public String inactiveDateTime;
public String lossUseTc;
public String lossUseTn;
public String othLossTc;
public String othLossTn;
public String overrideActionInd;
public String overrideBeginDateTime;
public String overrideDecnDateTime;
public String overrideEndDateTime;
public String paySmcTc;
public String paySmcTn;
public String prevRatingSn;
public String prflDateTime;
public String participantIdA;
public String ratingDateTime;
public String ratingSn;
public String rbaIssueId;
public String smcTc;
public String smcTn;
public String supplementalDecnTc;
public String supplementalDecnTn;
}
public class Fiduciary{
public String beginDateTime;
public String endDateTime;
public String birthCityNum;
public String birthStateCd;
public String birthdayDateTime;
public String deathDatetime;
public String competencyDecisionTypeCd;
public String competencyDecisionnTypeNum;
public String consolidationPayeeCd;
public String departmentNumber;
public String emailAddress;
public String empInd;
public String entlmtTypeCd;
public String ethicTypeCd;
public String eventDatetime;
public String externalId;
public String fidAttntnTxt;
public String fidDecisionCategoryTypeCd;
public String fidDecisionCategoryTypeNm;
public String fileNum;
public String firstName;
public String fullName;
public String firstNameKey;
public String functionalDescriptionText;
public String foreignServiceNumber;
public String genderCd;
public String healthcareProviderRlseInd;
public String lastName;
public String lastNameKey;
public String legacyPoaCd;
public String legacyEntitlementTypeCd;
public String middleName;
public String middleNameKey;
public String militaryPersonInd;
public String monthsPresntEmplyrNbr;
public String netWorthAmount;
public String nm;
public String nmKey;
public String noSsnReasonTypeCd;
public String ocptnTxt;
public String organizationTypeName;
public List&lt;PhoneNumber&gt; participantPhone; // the sample response doesn't show what's inside the participantPhone
public String personDeathCauseTypeNm;
public String personTypeNm;
public String pocTxt;
public String potntlDngrsInd;
public String proofDepncyInd;
public String prptnlPhraseTypeNm;
public String participantId;
public RelationshipPK participantRelationshipPK;
public String raceTypeNm;
public String rateTypeNm;
public String reviewDatetime;
public String substanceAmount;
public String seriousEmploymentHandicapInd;
public String slttnTypeNm;
public SensitivityLevel sensitivityLevel;
public String spinaBifidaInd;
public String ssnNumber;
public String ssnVrfctnStatusTypeCd;
public String stationOfJursidiction;
public String statusTypeCd;
public String suffixNm;
public String suffixNmKey;
public String servicerIdFunctionNbr;
public String taxAbtmntCd;
public String tempCustodianInd;
public String terminalDigitNumber;
public String titleText;
public String titleTypeNm;
public String vetInd;
public String vetTypeNm;
public String yearsPresentEmloyerNumber;
}
public class RelationshipPK{
public String fiduciaryInd;
public String participantIdA;
public String participantIdB;
public String participantRelationshipTypeName;
}
public class SensitivityLevel{
public String bdnStnNbr;
public String birlsFolderLctnTxt;
public String cd;
public String dgnstcSuprsnInd;
public String facilityTypeCd;
public String mortgageLoanId;
public String participantId;
public String reviewDatetime;
public String remarksText;
public String securityLevelTypeCd;
public String sensitivityLevelId;
public String sensitivityReasonTypeNum;
}

#### Constructors
##### `public VetDetails()`
---
#### Fields

##### `public bgsResult` → `String`


##### `public ee` → `EE`


##### `public eeResult` → `String`


##### `public emisResult` → `String`


##### `public mvi` → `MVI`


##### `public mviResult` → `String`


##### `public vaProfile` → `VAProfile`


##### `public vaProfileV1` → `VaProfileV1`


##### `public vaProfileV2` → `VaProfileV2`


##### `public vets360Result` → `String`


---

---
