| Session Class                                                   | Asset Class |
|  :----:                                                         |:----:       |
| [AcceptFriendRequest](https://github.com/Sightem/RoPP/wiki/Methods#acceptfriendrequest)                                         | [GetAssetInfo]() 
| [GetCSRF](https://github.com/Sightem/RoPP/wiki/Methods#getcsrf) |



***
### AcceptFriendRequest
**RoPP::Session::AcceptFriendRequest(long UID) → void**

🔐 Accept a user's friend request.

**Parameters:**

| Name        | Type        | Description |
| :----:      | :----:      | :----:      |
| UID         | `long`      | The ID of the user |

[View Source](https://github.com/Sightem/RoPP/blob/644de45a6858c27f58ab29c2d19f1693b16742c9/RoPP/session.cpp#L258)

Returns: `void`

**Example:**
```cpp
#include "RoPP/ropp.h"

int main()
{
    RoPP::Session session("your cookie");
    session.AcceptFriendRequest(1);
}
```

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