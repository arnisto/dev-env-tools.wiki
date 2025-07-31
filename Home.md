# Exemple :
### Use the DevVisibility component to display Google Login Button on development env but not in Production mode.
`<DevVisibility allowedViews={['all']} allowedEnvs={['development']}>
  <GoogleLoginButton />
</DevVisibility>`
## Development view
<img width="516" height="540" alt="signin dev" src="https://github.com/user-attachments/assets/cc6e5fce-a381-49e8-8de6-ab8bc005f718" />

## Production view
<img width="506" height="412" alt="sign in prod" src="https://github.com/user-attachments/assets/3fc2228c-94c5-4589-8aa9-a7e18790d8b3" />

**With the same logic we could use it for brainstorming and better ux/test env**