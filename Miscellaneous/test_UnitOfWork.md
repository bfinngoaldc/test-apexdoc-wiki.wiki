
Copyright (c), FinancialForce.com, inc
All rights reserved.
Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:
- Redistributions of source code must retain the above copyright notice,
this list of conditions and the following disclaimer.
- Redistributions in binary form must reproduce the above copyright notice,
this list of conditions and the following disclaimer in the documentation
and/or other materials provided with the distribution.
- Neither the name of the FinancialForce.com, inc nor the names of its contributors
may be used to endorse or promote products derived from this software without
specific prior written permission.
THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES
OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL
THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS
OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY
OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## Fields

### `private MY_SOBJECTS` → `List<Schema.SObjectType>`


---
## Methods
### `private static void testRegisterRecycleBinEmpty()`

`ISTEST`
### `private static void testRegisterPermanentlyDeleted()`

`ISTEST`
### `private static void testRegisterPermanentlyDeletedByList()`

`ISTEST`
### `private static void TestAsSetupSObject()`

`ISTEST`
### `private static void testRegisterDirty()`

`ISTEST`
### `private static void testMockAllIdentities()`

`ISTEST`
### `private static void testUnitOfWorkEmail()`

`ISTEST`
### `private static void testUnitOfWorkNewDirtyDelete()`

`ISTEST`
### `private static void assertResults(String prefix)`
### `private static void testDerivedUnitOfWork_CommitSuccess()`

`ISTEST`

Create uow with new records and commit Testing: - Correct events are fired when commitWork completes successfully

### `private static void testDerivedUnitOfWork_CommitDMLFail()`

`ISTEST`

Create uow with data that results in DML Exception Testing: - Correct events are fired when commitWork fails during DML processing

### `private static void testDerivedUnitOfWork_CommitDoWorkFail()`

`ISTEST`

Create uow with work that fails Testing: - Correct events are fired when commitWork fails during DoWork processing

### `private static void testRegisterDirty_ExpectReplacement()`

`ISTEST`

Try registering two instances of the same record as dirty. Second register should overwrite first. Testing: - Exception is thrown stopping second registration

### `private static void testRegisterDirty_field()`

`ISTEST`

Try registering a single field as dirty. Testing: - field is updated

### `private static void testRegisterUpsert()`

`ISTEST`
### `private static void assertEvents(List<String> expectedEvents, List<String> actualEvents, Set<Schema.SObjectType> expectedTypes, Set<Schema.SObjectType> actualTypes)`

Assert that actual events exactly match expected events (size, order and name) and types match expected types

---
## Classes
### DerivedUnitOfWorkException

**Inheritance**

DerivedUnitOfWorkException


### FailDoingWork

DoWork implementation that throws exception during processing


**Implemented types**

[iWorker](./iWorker.md)

#### Methods
##### `public void doWork()`
---

### FailDoingWorkException

**Inheritance**

FailDoingWorkException


### Mock_SendEmailWork

Mock implementation of UnitOfWork.SendEmailWork


**Implemented types**

[UnitOfWork.iEmailWork](UnitOfWork.iEmailWork)

#### Constructors
##### `public Mock_SendEmailWork()`
---
#### Fields

##### `private doWorkWasCalled` → `boolean`


---
#### Methods
##### `public void registerEmail(Messaging email)`
##### `public void doWork()`
---

---
