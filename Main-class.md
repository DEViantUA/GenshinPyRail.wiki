## Main class:

``GenPyRail`` - Is the main class for creating data.

### Arguments:

``cookies`` - Cookies from HoYoLab.<br>
* ```{"ltuid_v2": 144184283, "ltoken_v2": "v2_CAISDGM5b3FG3KgGKMLimeUGMP-93URCC2Jic19c2Vh", "ltmid_v2": "1kfexfvrbqd_hy"}```<br>
* ```{"ltuid": 144184283, "ltoken": "CAISDGM5b3FG3KgGKMLimeUGMP93URCC2Jic19c2Vh"}```

``lang`` - Language in which the data will be displayed.
* List of supported languages: [Support-Lang](https://github.com/DEViantUA/GenshinPyRail/wiki/Support-Lang)


### Class functions:
* ``set_lang(lang)`` - Change the client language. 
* ``set_by_uid(uid)`` - Set UID for client<br>
    - ``uid`` - Game account ID in the game. (Required parameter)
    - ``cookie`` - If you want to change client cookies. (Default None)
    - ``lang`` - If you want to change the client's language. (Default None)
* ``set_left_user(uid, hoyolab_id = 0, games = "genshin")`` - Set a UID not associated with an account cookie.
    - ``uid`` - Game account ID in the game. (Required parameter)
    - ``hoyolab_id `` - HoYoLab account ID. (Default 0)
    - ``games`` - The game the UID belongs to: ``genshin`` or ``rail``. (Default genshin)
* ``full_set_account()`` - Loop returning each user account.
    - ``cookie`` - If you want to change client cookies. (Default None)
    - ``lang`` - If you want to change the client's language. (Default None)



***

## Example:

### set_lang():
``` python

from genshinpyrail import genshinpyrail
import asyncio
import aiohttp

cookie = {"ltuid_v2": 144184283, "ltoken_v2": "v2_CAISDGM5b3FG3KgGKMLimeUGMP-93URCC2Jic19c2Vh", "ltmid_v2": "1kfexfvrbqd_hy"}
module = genshinpyrail.GenPyRail(cookie, "en")

async def main():
   client = await module.set_lang("en")

asyncio.run(main())
```

### set_by_uid():
``` python

from genshinpyrail import genshinpyrail
import asyncio
import aiohttp

cookie = {"ltuid_v2": 144184283, "ltoken_v2": "v2_CAISDGM5b3FG3KgGKMLimeUGMP-93URCC2Jic19c2Vh", "ltmid_v2": "1kfexfvrbqd_hy"}
module = genshinpyrail.GenPyRail(cookie, "en")

async def main():
   client = client = await module.set_by_uid(724281429)

asyncio.run(main())
```

### set_left_user():
``` python

from genshinpyrail import genshinpyrail
import asyncio
import aiohttp

cookie = {"ltuid_v2": 144184283, "ltoken_v2": "v2_CAISDGM5b3FG3KgGKMLimeUGMP-93URCC2Jic19c2Vh", "ltmid_v2": "1kfexfvrbqd_hy"}
module = genshinpyrail.GenPyRail(cookie, "en")

async def main():
   client = client = await module.set_left_user(724281429, game = "genshin")

asyncio.run(main())
```

### full_set_account():
``` python

from genshinpyrail import genshinpyrail
import asyncio
import aiohttp

cookie = {"ltuid_v2": 144184283, "ltoken_v2": "v2_CAISDGM5b3FG3KgGKMLimeUGMP-93URCC2Jic19c2Vh", "ltmid_v2": "1kfexfvrbqd_hy"}
module = genshinpyrail.GenPyRail(cookie, "en")

async def main():
   async for client in module.full_set_account():
       print(client.uid)
       print(client.game)

asyncio.run(main())
```


## Return: 

> [!IMPORTANT]
> The class itself defines the game and returns the desired class depending on the game, except when you use ``set_left_user()`` then you must specify the game yourself.

### GenshinUser: 
* Will return for ``Genshin`` players
* Documentation: [Read](https://github.com/DEViantUA/GenshinPyRail/wiki/Genshin-Class)

### StarRaillUser: 
* Will return for ``Honkai Star Raill`` players
* Documentation: [Read](https://github.com/DEViantUA/GenshinPyRail/wiki/Genshin-Class)