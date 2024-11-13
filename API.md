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


## getMe

```js
var r = await APIOC.getMe();
```

Cette fonction permet de renvoyer l'utilisateur actif



# Fonctions de l'api APIOC

Ces fonctions utilisent de manière sous jacente l'API OC
Pour savoir comment ça fonctionne, je vous renvoie à l'introduction.
Sachez cependant que l'accès à ses fonctions nécéssite que vous soyez 
connectés sur l'application OpenClassrooms

---

## getMe

<span class="fn">APIOC.getMe</span>()

Description:
Fonction asynchrone qui permet de renvoyer l'utilisateur actif

Retourne:
- <span class="tok">struct</span>

```js
var r = await APIOC.getMe();
```