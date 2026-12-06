---
title: giantscript
layout: post
---

peut-être voulez-vous transformer du texte en musique.

comme il y a 12 notes, 12 lettres suffisent.

mais si vous voulez des accords ?
mettons les accords majeurs, mineurs et diminués de chacune des notes,
vous obtenez 12 x 3 = 36 accords possibles,
et ça rentre plus.

mais on peut ruser,
en imaginant un système de **coordonnées**.

ce système est le suivant :
on peut identifier un accord musical par son rôle dans la gamme
(de 1 à 7, ou plutôt de I à vii),
gamme qu'on peut identifier par une fondamentale
(une des 12 notes)
et un mode (y'en a 7).

et v'là t'y pas que 12 + 7 + 7 ça fait toupile 26.
soit toupile comme les lettres de l'alphabet.

en gros,
c'est un
**mapping de une lettre vers un accord**,
mais c'est un mapping un peu sympa,
parce que c'est coloré, y'a plein de modes
et les lettres donnent pas toujours le même accord à chaque fois
(parce que la fondamentale ou le mode peut décaler).

voilà. j'appelle ça giantscript en référence à coltrane.

---

dans le but de rendre ça le plus musical / le moins moche possible,
l'astuce va être dans le fait de mapper les lettres en fonction de leur fréquence dans la langue :

- un "a" ou un "e" peut être "majeur", ou bien "jouer l'accord I"
- à l'inverse, pour pas entendre trop de locrien, on va mapper ça à un "k" ou un "w"

je demande à claude de coder tout ça parce que j'ai pas le temps,
et vous pouvez même essayer :

[giantscript démo](https://1363v4.github.io/giantscript/)

j'ai mis le code
[dans le repo](https://github.com/1363V4/giantscript)
si ça vous intéresse.

---

pour la bonne bouche, le mapping suggéré par claude:

```python
notes = {
    "c": "C",
    "u": "C#",
    "d": "D",
    "q": "D#",
    "o": "E",
    "f": "F",
    "l": "F#",
    "g": "G",
    "b": "G#",
    "m": "A",
    "v": "A#",
    "p": "B",
}
modes = {
    "t": "ionian",
    "r": "aeolian",
    "h": "mixolydian",
    "j": "dorian",
    "w": "lydian",
    "k": "phrygian",
    "x": "locrian",
}
degrees = {
    "e": 1,
    "a": 5,
    "s": 4,
    "i": 6,
    "n": 2,
    "y": 3,
    "z": 7
}
```

c'est pas forcément terrible...
trop de hate sur les modes,
j'ai pas l'impression que les notes soient rangés sur le cercle des quintes,
et trop de hate sur les degrés aussi.

pour une v2, faudrait choisir la note de départ au hasard,
ensuite faire le mapping notes sur cercle des quintes
(parce que ce con, je lui dis fais les lettres équiprobables,
mais ça fait pas de sens en vrai),
et finir avec modes et degrés.
