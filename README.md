Développement Web - TP5

Partie 1

Question 1.1: Donner la liste des en-têtes de la réponse HTTP du serveur.

- Connection: keep-alive
- Date: Fri, 19 Sep 2025 22:36:43 GMT
- Keep-Alive: timeout=5
- Transfer-Encoding: chunked

Question 1.2: Donner la nouvelle liste des en-têtes de la réponse HTTP du serveur.

- Connection: keep-alive
- Content-Length: 20
- Content-Type: application/json
- Date: Sun, 21 Sep 2025 04:16:15 GMT
- Keep-Alive: timeout=5

Question 1.3: Que contient la réponse reçue par le client ?

Le client ne reçoit aucune réponse

Question 1.4: Quelle est l'erreur affichée dans la console Retrouver sur https://nodejs.org/api le code d’erreur affiché.

```txt
Error: ENOENT: no such file or directory, open 'C:\Users\Micka\Documents\DEV_WEB\devweb-TP5\index.html'
    at async open (node:internal/fs/promises:642:25)
    at async Object.readFile (node:internal/fs/promises:1279:14) {
  errno: -4058,
  code: 'ENOENT',
  syscall: 'open',
  path: 'C:\\Users\\Micka\\Documents\\DEV_WEB\\devweb-TP5\\index.html'
}
```

Question 1.5: Donner le code de requestListener() modifié avec gestion d'erreur en async/await.



Question 1.6: Indiquer ce que cette commande a modifié dans votre projet.

Un nouveau dossier node_modules a été créé et les fichiers package.json et package-lock.json ont été modifiés.

Question 1.7: Quelles sont les différences entre les scripts http-dev et http-prod ?

-http-dev lance le serveur avec nodemon, ce qui permet le rechargement automatique à chaque modification du code.

-http-prod lance le serveur avec node uniquement, sans rechargement automatique.

Question 1.8: Donner les codes HTTP reçus par votre navigateur pour chacune des 4 pages précédentes.

- `http://localhost:8000/index.html` : 200 (OK)
- `http://localhost:8000/random.html` : 200 (OK)
- `http://localhost:8000/` : 404 (Not Found)
- `http://localhost:8000/dont-exist` : 404 (Not Found)

Partie II

Question 2.1: Donner les URL des documentation de chacun des modules installés par la commande précédente.

- Documentation du module [express](https://expressjs.com/en/api.html)
- Documentation du module [http-errors](https://www.npmjs.com/package/http-errors)
- Documentation du module [loglevel](https://www.npmjs.com/package/loglevel)
- Documentation du module [morgan](https://www.npmjs.com/package/morgan)

Question 2.2 - Vérifier que les 3 routes fonctionnent.

Après avoir exécuté la commande `npm run express-dev` :
- `localhost:8000` affiche "Hello World!"
- `localhost:8000/index.html` affiche "Hello World!"
- `localhost:800/random/15` affiche une liste de 15 nombres aléatoires.

Question 2.3: Lister les en-têtes des réponses fournies par Express. Lesquelles sont nouvelles par rapport au serveur HTTP ?

Nouvelles: 
- Accept-Ranges: bytes
- Cache-Control: public, max-age=0
- Etag: W/"a5-1996a9da8a5"
- Last-Modified: Sun, 21 Sep 2025 04:52:21 GMT
- X-Powered-By: Express
Ancienne:
- Connection: keep-alive
- Content-Length: 165
- Content-Type: text/html; charset=utf-8
- Date: Mon, 22 Sep 2025 06:19:46 GMT
- Keep-Alive: timeout=5

Question 2.4: Quand l'événement "listening" est-il déclenché ?

L’événement listening est déclenché après que le serveur a démarré et qu’il est prêt à accepter des connexions sur l’adresse et le port définis.

Question 2.5: Indiquer quelle est l'option (activée par défaut) qui redirige "/" vers "/index.html".

```javascript
app.use(express.static("static"));
```
index est l'option par défaut.

Question 2.6: Visiter la page d'accueil puis rafraîchir (Ctrl + R) et ensuite forcer le rafraîchissement (Ctrl + Shift + R). Quels sont les codes HTTP sur le fichier style.css ? Justifier.

-Ctrl+R:"304"
-Ctrl+Shif+R: "200"

