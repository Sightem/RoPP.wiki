| Session Class     |
|  :----:  | 
| [GetCSRF](https://github.com/Sightem/RoPP/wiki/Methods#getcsrf)


***

### GetCSRF

**RoPP::Sesion::GetCSRF() → std::string**


🔐 Retrieves the latest CSRF token issued for the cookie.

[View Source](https://github.com/Sightem/RoPP/blob/644de45a6858c27f58ab29c2d19f1693b16742c9/RoPP/session.cpp#L5) 

Returns: `std::string`

**Example**
```cpp
#include "RoPP/ropp.h"

int main()
{
    RoPP::Session session("your cookie");
    printf(session.GetCSRF().c_str());
}
```



***