

**Inheritance**

VCR_CaseRepo


**Author** Booz Allen


**TestVisible**  private static VCR_CaseRepo memoizedCaseRepo;    An internally available getter that returns the memoized version if available.    This allows us to only have one instance of the repo at a time  private static VCR_CaseRepo caseRepo {     get {          if (memoizedCaseRepo == null) {                 memoizedCaseRepo = new VCR_CaseRepo();              }            return memoizedCaseRepo;         }     } Using FetchById with defaultSelectFields List&lt;Case&gt; cases = caseRepo.fetchById(recordId); Using FetchById with additional fields Set&lt;String&gt; myAdditionalFields = new Set&lt;String&gt;{'FieldName'}; List&lt;Case&gt; cases = caseRepo.fetchById(recordId, myAdditionalFields);

## Constructors
### `public VCR_CaseRepo()`

Constructor function for VCR_CaseRepo. Calls super constructor which sets this.sObjectType to 'Case'  Adds additional defaultSelectFields

---
