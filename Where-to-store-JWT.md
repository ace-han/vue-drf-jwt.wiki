As per    
https://dev.to/rdegges/please-stop-using-local-storage-1i04
https://stackoverflow.com/questions/34817617/should-jwt-be-stored-in-localstorage-or-cookie

***We should stop store JWT in localStorage. Instead, we should store JWT in Cookie***

* Single Page Application (SPA)     
***Cookie***
* Mobile    
***Android: SharedPreferences***    
***iOS: KeyChain or UserDefault***    
* Weapp and likewise app    
***localStorage***   
(Yes, localStorage. But we can do it with `weapp-cookie` to keep aligned with the operations in `SPA`)