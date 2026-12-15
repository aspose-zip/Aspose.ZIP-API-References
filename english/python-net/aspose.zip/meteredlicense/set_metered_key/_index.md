---
title: set_metered_key method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip/meteredlicense/set_metered_key/
---

<a id="member-set_metered_key"></a>

## MeteredLicense.set\_metered\_key method {#member-set_metered_key-a5b8a5c80c5bc8f31b77}

Sets metered public and private keys.

```python
def set_metered_key(self, arg0: str, arg1: str) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|`str`|The public key.|
|`arg1`|`str`|The private key.|

### Remarks

If you purchase metered license, this API should be called on application startup, normally, this is enough. However, if metered fails to upload consumption data during 24 hours period, the license will be set to evaluation status. To avoid such case, you should regularly check the license status If it is evaluation status, call this API again.

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [MeteredLicense](/zip/python-net/aspose.zip/meteredlicense/)

