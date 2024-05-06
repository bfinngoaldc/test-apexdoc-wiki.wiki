

**Inheritance**

VCR_ProgressNoteRepo


**Author** Booz Allen


**TestVisible**  private static VCR_ProgressNoteRepo memoizedProgressNoteRepo;    An internally available getter that returns the memoized version if available.    This allows us to only have one instance of the repo at a time  private static VCR_ProgressNoteRepo pnRepo {     get {          if (memoizedProgressNoteRepo == null) {                 memoizedProgressNoteRepo = new VCR_ProgressNoteRepo();              }            return memoizedProgressNoteRepo;         }     } Using FetchById with defaultSelectFields List&lt;VCC_Progress_Note__c&gt; prognotes = pnRepo.fetchById(recordId); Using FetchById with additional fields Set&lt;String&gt; myAdditionalFields = new Set&lt;String&gt;{'FieldName'}; List&lt;VCC_Progress_Note__c&gt; prognotes = pnRepo.fetchById(recordId, myAdditionalFields);

## Constructors
### `public VCR_ProgressNoteRepo()`

Constructor function for VCR_ProgressNoteRepo. Calls super constructor which sets this.sObjectType to 'ProgressNote'  Adds additional defaultSelectFields

---
