Welcome to the WSUS wiki!
### Situation: Post instalation tasks ####
Error: Microsoft.UpdateServices.Internal.ApiRemoting threw an exception. ---> System.UnauthorizedAccessException: Access to the path 'Update Services' is denied

Obs: This error be writed on WSUS post installtion log on following location: localuserprofile\appdata\local\temp

***Solution: On WSUSPool--> Advanced Settings --> Identitiy change account to Network Service


