
`SUPPRESSWARNINGS`
---
## Fields

### `private bypassCallout` → `Boolean`

`TESTVISIBLE` 

---
## Methods
### `public VCC_BridgDemographicsRS getDemographicsBridg(VCC_BridgRequest rq)`
### `public static HttpResponse callBridg(VCC_BridgRequest rq, String serviceName)`

`TESTVISIBLE`

Callout to DIVA remote service

#### Parameters

|Param|Description|
|---|---|
|`rq`|Request|
|`serviceName`|Name of vccEndpoint Custom MD record for endpoint utility|

#### Returns

|Type|Description|
|---|---|
|`HttpResponse`|`HTTP` Response|

#### Throws

|Exception|Description|
|---|---|
|`'`|HDRClientException'|

### `private static VCC_Enum handleStatusCode(Integer statusCode)`
---
## Classes
### HDRClientException

**Inheritance**

HDRClientException


---
