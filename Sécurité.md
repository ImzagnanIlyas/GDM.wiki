## Contenu

1. <a href="#Auth"> Authentification </a>
2. <a href="#Cryptage"> Cryptage de l'URL </a>

<a name="Auth" />

## Authentification

**L'application dispose d'un système d'authentification multiple, c'est-à-dire chaque espace a sa propre connexion.**
+ Pour les 3 espaces (Médecin, Pharmacie, Examinateur) ont une authentification similaire, ici l'exemple de l'espace Médecin :
<br>L'utilisateur doit saisir son INPE* et son mot de passe, ces données sont récupérables auprès du ministère. Ainsi, il peut cocher l'option «se souvenir de moi» pour éviter à chaque fois de s'authentifier.

[![image.png](https://i.postimg.cc/QtJyvwhg/image.png)](https://i.postimg.cc/QtJyvwhg/image.png)

> **INPE:** (Identifiant National des Professionnels de Santé et des Etablissements de Santé) est un numéro composé de neuf (9) chiffres, affecté par l’ANAM (Agence nationale de l'assurance maladie) aux Professionnels de la Santé et aux Etablissements de Santé au Maroc. Il est utilisé par les organismes gestionnaires de l’AMO (Assurance maladie obligatoire) pour le service des prestations 

+ Pour l'espace Patient :
<br>Le patient doit saisir son CIN et son mot de passe, ces données sont récupérables auprès du ministère. Ainsi, il peut cocher l'option «se souvenir de moi» pour éviter à chaque fois de s'authentifier.

[![image.png](https://i.postimg.cc/wvq2Pk2n/image.png)](https://postimg.cc/p9SK5zgB)

---

<a name="Cryptage" />

## Cryptage de l'URL

Les données qui sont passés dans les URLs (Uniform Resource Locator) de l'application comme les identifiants sont cryptés par le mécanisme de cryptage de Laravel.<br>
Par exemple l'URL ci-dessous : 

`http://MILAFI.test/medecin/consultation/informations/17`

s'affiche comme ça :

`http://MILAFI.test/medecin/consultation/informations/eyJpdiI6IkxKRXZtS0Z2Y1wvelhJMlB4UjJoOENRPT0iLCJ2YWx1ZSI6IjFZYUpTeVQ2TFdHNkt4ZGpHUFlVWkE9PSIsIm1hYyI6ImM2MzEwYTU4NzQxOWE2N2M4MTJmNDQ0MGI3Zjc4MTUyMmE4MzY2NWVjZjZlNzBhNzE5NWU0ZGUxY2Q5Yzc2MDgifQ==`