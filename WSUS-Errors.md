Welcome to the WSUS wiki!
Situation: Post instalation tasks
Error: Microsoft.UpdateServices.Internal.ApiRemoting threw an exception. ---> System.UnauthorizedAccessException: Access to the path 'Update Services' is denied

Solution: On WSUSPool--> Advanced Settings --> Identitiy change account to Network Service


