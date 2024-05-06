

**Inheritance**

VCR_AccountRepo


**Author** Booz Allen


**TestVisible**  private static VCR_AccountRepo memoizedAccountRepo;    An internally available getter that returns the memoized version if available.    This allows us to only have one instance of the repo at a time  private static VCR_AccountRepo accountRepo {     get {          if (memoizedAccountRepo == null) {                 memoizedAccountRepo = new VCR_AccountRepo();              }            return memoizedAccountRepo;         }     }


**AuraEnabled**     public static List&lt;Account&gt; getPersonAccountsForLWC(){         try {             return accountRepo.fetchPersonAccountsWithContactInfo();         } catch (Exception e) {             AuraHandledException except = new AuraHandledException(e.getMessage());             Sets the message so we can check it in  our test classes             except.setMessage(e.getMessage());             throw except;         }     } } Using FetchById with defaultSelectFields  VCR_AccountRepo repo = new VCR_AccountRepo();  List&lt;Account&gt; accounts = repo.fetchById(recordId); Using FetchById with additional fields VCR_AccountRepo repo = new VCR_AccountRepo(); Set&lt;String&gt; myAdditionalFields = new Set&lt;String&gt;{'PersonContactId'}; List&lt;Account&gt; accs = repo.fetchById(recordId, myAdditionalFields);

## Constructors
### `public VCR_AccountRepo()`

Constructor function for VCR_AccountRepo. Calls super constructor which sets this.sObjectType to 'Account'  Adds additional defaultSelectFields

---
## Methods
### `public List<Account> fetchPersonAccountsWithContactInfo()`

Example:

#### Returns

|Type|Description|
|---|---|
|`List<Account>`|List<Account> returns a list of Person accounts with contact information.|

---
