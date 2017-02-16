# IotaCoreApi.GetTrytes Method 
 

Gets the raw transaction data (trytes) of a specific transaction. These trytes can then be easily converted into the actual transaction object using the constructor of Transaction

**Namespace:**&nbsp;<a href="N_Iota_Lib_CSharp_Api_Core">Iota.Lib.CSharp.Api.Core</a><br />**Assembly:**&nbsp;IotaApi (in IotaApi.dll) Version: 0.9.0.24212 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public GetTrytesResponse GetTrytes(
	params string[] hashes
)
```


#### Parameters
&nbsp;<dl><dt>hashes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />The hashes of the transactions</dd></dl>

#### Return Value
Type: <a href="T_Iota_Lib_CSharp_Api_Core_GetTrytesResponse">GetTrytesResponse</a><br />a <a href="T_Iota_Lib_CSharp_Api_Core_GetTrytesResponse">GetTrytesResponse</a> containing a list of trytes

## See Also


#### Reference
<a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi Class</a><br /><a href="N_Iota_Lib_CSharp_Api_Core">Iota.Lib.CSharp.Api.Core Namespace</a><br />