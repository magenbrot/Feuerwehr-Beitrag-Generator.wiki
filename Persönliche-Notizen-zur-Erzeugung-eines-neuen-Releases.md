# Neues Release

Bei Release Versionsnummer in package.json anpassen.
Danach commit und push zu Github

**TODO** bei release:
* Versionsnummer bump in package.json
* git add <files> # Änderungen adden
* git commit -m "tolle Commit message" # Commit erstellen
* git tag 2024.04.08 # Commit taggen
* git push --atomic origin main 2024.04.08 # alles zu Github pushen

## Github Actions

**Github Actions momentan deaktiviert!**

Github Actions machen nun:
1. ein neues Release, da der Commit einen Tag hatte
2. bauen das Docker Image und pushen an Docker.Hub und Github.Repos

# Release lokal testen

```
docker pull node:lts-alpine
docker pull nginx:stable-alpine
docker build -t magenbrot/ffpostcreator .
docker run -it -p 8080:80 --rm --name ffpostcreator magenbrot/ffpostcreator:latest
```

Testen: http://localhost:8080/

An den Docker Hub pushen (machen jetzt Github Actions)
`docker push magenbrot/ffpostcreator`

# Eingesetzte Software

Nachschauen, ob neue Versionen erschienen sind. Dann ggf. Version in package.json anpassen, Image bauen und testen.

Deps:
* https://www.npmjs.com/package/bulma
* https://www.npmjs.com/package/vue

devDeps:
* https://www.npmjs.com/package/@vitejs/plugin-vue
* https://www.npmjs.com/package/moment
* https://www.npmjs.com/package/sass
* https://www.npmjs.com/package/vite
