Due to limitations put on ESI routes concerning evemails, to use this app you will need to create your own ESI access key.
With many subsequent users making multiple "send evemail" requests to the API, the ESI key can be banned by CCP. 

To create your ESI key, you only need an eve online account.
1. Go to [developers.eveonline.com](https://developers.eveonline.com/)
2. Choose `Manage Applications`
3. Choose `Create New Application`
4. Pick a name and a description (It does not matter)
5. Select the connection type to `Authentication & API Access`
6. Pick the following [scopes](https://github.com/adreline/quickdraft/wiki/ESI-Scopes) 
7. Set `Callback Url` to `https://localhost/eveauth/callback`
8. Select `Create Your Application`

