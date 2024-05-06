

**Inheritance**

VCR_TaskRepo


**Author** Booz Allen


**TestVisible**  private static VCR_TaskRepo memoizedTaskRepo;    An internally available getter that returns the memoized version if available.    This allows us to only have one instance of the repo at a time  private static VCR_TaskRepo taskRepo {     get {          if (memoizedTaskRepo == null) {                 memoizedTaskRepo = new VCR_TaskRepo();              }            return memoizedTaskRepo;         }     } Using FetchById with defaultSelectFields List&lt;Task&gt; tasks = taskRepo.fetchById(recordId); Using FetchById with additional fields Set&lt;String&gt; myAdditionalFields = new Set&lt;String&gt;{'Phone'}; List&lt;Task&gt; tasks = taskRepo.fetchById(recordId, myAdditionalFields);

## Constructors
### `public VCR_TaskRepo()`

Constructor function for VCR_TaskRepo. Calls super constructor which sets this.sObjectType to 'Task'  Adds additional defaultSelectFields

---
