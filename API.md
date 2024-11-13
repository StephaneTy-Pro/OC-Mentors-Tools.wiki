---
<style>
.tok{
  /* https://libocca.org/#/api/device/buildKernel */
  --blue: #0880B9; /* font-wigth:600; pour certain tokens */
  --orange: #e96900;
  --grey: #525252;
  color: var(--orange);
  font-family: Roboto Mono,Monaco,courier,monospace;
  letter-spacing: .05rem;
  font-size: .8rem;
  font-wigth: 100;
}

.fn{
  /* https://libocca.org/#/api/device/buildKernel */
  --blue: #0880B9; /* font-wigth:600; pour certain tokens */
  --orange: #e96900;
  --grey: #525252;
  color: var(--blue);
  font-family: Roboto Mono,Monaco,courier,monospace;
  font-size: .8rem;
  font-wigth: 600;
}

</style>
---


# Fonctions de l'api APIOC

Ces fonctions utilisent de manière sous jacente l'API OC
Pour savoir comment ça fonctionne, je vous renvoie à l'introduction.
Sachez cependant que l'accès à ses fonctions nécéssite que vous soyez 
connectés sur l'application OpenClassrooms

## getMe

```js
var r = await APIOC.getMe();
```

Cette fonction permet de renvoyer l'utilisateur actif




---

## getUser

<span class="fn">APIOC.getUser</span>( <span class="tok">integer</span> userId )


Description:
Fonction asynchrone qui permet de renvoyer les informations liées à l'utilisateur
dont le numéro est passé en paramètre

Paramètres:
- userId: (entier) le numéro d'identification de l'utilisateur recherché


Retourne:
- <span class="tok">struct</span>

```js
var r = await APIOC.getUser(7688561);
// il s'agit ici de l'id de l'auteur à remplacer
```

---