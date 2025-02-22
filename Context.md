# Class: Context

The **Context** class is used to store the information about an ARDI data context. 

## Member Variables

|Name|Description|
|----|------|
|**name**|The name of the context|
|**consolidator**|The port to use to contact the consolidator (used for live data)|
|**submission**|The port to use to submit new data|
|**server**|In some cases, the consolidator may be on a different server to the ARDI core web services|

## Usage
Context objects are usually found in the [Server](Server) object.