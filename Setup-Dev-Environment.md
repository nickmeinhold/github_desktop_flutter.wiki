

## Setup Firebase Services

### Hosting

(need to redo this and make sure it's still current) 

If required, install the cli. 

First make sure you are signed in:

```
firebase login
```

From `build/web` run:

```
firebase init
```

Choose Hosting

- What do you want to use as your public directory? 
  - `build/web`
- Configure as a single-page app? 
  - `Yes` 
- File ./index.html already exists. Overwrite? 
  - `No`

Specify your site in firebase.json 
- Add your site name to the firebase.json configuration file.

```Json
{
  "hosting": {
    "site": "flutter-github-desktop",
    "public": "public",
    ...
  }
}
```

## cloud Functions 

```
firebase functions:config:set github.client_id="YOUR_CLIENT_ID" github.client_secret="YOUR_CLIENT_SECRET"
```