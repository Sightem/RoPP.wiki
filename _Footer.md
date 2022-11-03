
***
### GetCSRF

**RoPP::Session::GetCSRF() → std::string**

:closed_lock_with_key: Retrieves the CSRF token of the cookie

[View Source](https://github.com/Sightem/RoPP/blob/644de45a6858c27f58ab29c2d19f1693b16742c9/RoPP/session.cpp#L5)

Returns: `std::string`

**Example:**
```cpp
#include "RoPP/ropp.h"

int main()
{
    RoPP::Session session("account cookie");
    printf(session.GetCSRF().c_str());
}
```


***
