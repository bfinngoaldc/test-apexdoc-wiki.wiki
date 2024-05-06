
[VCC_MPI_HTTP](./VCC_MPI_HTTP.md)
 &gt; 
VCCMPIClient

## Constructors
### `public VCCMPIClient(String userId, String icn)`
### `public VCCMPIClient()`
---
## Properties

### `private requestFactory` → `VCC_MPIRequestFactory`


---
## Methods
### `public VCC_MpiRetrieveRS mpiRetrieve(VCC_MpiRetrieveRQ mpiRetrieveRQ)`
### `public VCC_MPISearchResponse searchMPI(Map<String,Object> calloutParams)`
### `public String mpiCorrelate(Map<String,String> params)`
### `public static HttpRequest createRequest(String httpRequestMethod, String requestBody, String endpointMD)`

*Inherited*

### `public static HttpResponse dispatchRequest(HttpRequest request)`

*Inherited*

---
