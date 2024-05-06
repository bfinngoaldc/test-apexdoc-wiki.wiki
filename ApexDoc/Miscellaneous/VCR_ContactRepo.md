

**Inheritance**

VCR_ContactRepo


**Author** Booz Allen


**TestVisible**  private static VCR_ContactRepo memoizedContactRepo;    An internally available getter that returns the memoized version if available.    This allows us to only have one instance of the repo at a time  private static VCR_ContactRepo contactRepo {     get {          if (memoizedContactRepo == null) {                 memoizedContactRepo = new VCR_ContactRepo();              }            return memoizedContactRepo;         }     } Using FetchById with defaultSelectFields List&lt;Contact&gt; contacts = contactRepo.fetchById(recordId); Using FetchById with additional fields Set&lt;String&gt; myAdditionalFields = new Set&lt;String&gt;{'FirstName'}; List&lt;Contact&gt; contacts = contactRepo.fetchById(recordId, myAdditionalFields);

## Constructors
### `public VCR_ContactRepo()`

Constructor function for VCR_ContactRepo. Calls super constructor which sets this.sObjectType to 'Contact'  Adds additional defaultSelectFields

---
