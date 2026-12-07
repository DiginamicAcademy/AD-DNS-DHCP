# Syllabus : Active Directory, DNS et DHCP

## 1. Fiche signalétique

| Rubrique | Contenu |
|---|---|
| Intitulé | Active Directory, DNS et DHCP |
| Titres visés | Technicien supérieur systèmes et réseaux (TSSR, RNCP42463), niveau 5, délivré par le ministère du Travail et des Solidarités ; Administrateur d'infrastructures sécurisées (AIS, RNCP37680), niveau 6, délivré par le ministère du Travail et des Solidarités |
| Blocs visés | RNCP42463BC02 "Exploiter les éléments de l'infrastructure" ; RNCP37680BC01 "Administrer et sécuriser les infrastructures" |
| Durée | 0,5 jour, soit 3 h 30 |
| Mode de déroulement | mixte : présentiel, distanciel ou mode mixte |
| Encadrement | formateur ou formatrice |
| Version du cours | v1.0.4 |

## 2. Public visé

Le module s'adresse aux apprenants qui préparent :

- le titre professionnel Technicien supérieur systèmes et réseaux (TSSR,
  RNCP42463), pour le bloc BC02 "Exploiter les éléments de l'infrastructure" ;
- le titre professionnel Administrateur d'infrastructures sécurisées (AIS,
  RNCP37680), pour le bloc BC01 "Administrer et sécuriser les infrastructures".

## 3. Prérequis

Le cours ne pose aucun prérequis formel : il part des définitions d'Active
Directory, de DNS et de DHCP. Une familiarité avec un poste de travail Windows
et avec les notions de base d'un réseau IP (adresse, masque de sous-réseau,
passerelle) facilite la lecture des commandes et des exemples.

## 4. Objectifs pédagogiques et contribution au bloc

À la fin du module, vous saurez :

1. Expliquer le rôle d'Active Directory et l'intérêt d'un annuaire centralisé.
2. Décrire les fonctions, les avantages et les vulnérabilités d'un contrôleur
   de domaine.
3. Présenter le protocole LDAP et le contenu de l'annuaire.
4. Expliquer la résolution de noms, de NetBIOS à DNS, et le fonctionnement
   d'une requête DNS.
5. Décrire l'échange DHCP (DORA) et la notion de bail.

### Contribution au bloc RNCP42463BC02 : Exploiter les éléments de l'infrastructure

Le cours travaille les compétences suivantes :

- Exploiter un réseau IP ;
- Gérer les accès et la sécurité dans un environnement hybride.

### Contribution au bloc RNCP37680BC01 : Administrer et sécuriser les infrastructures

Le cours travaille les compétences suivantes :

- Appliquer les bonnes pratiques dans l'administration des infrastructures ;
- Administrer et sécuriser les infrastructures réseaux ;
- Administrer et sécuriser les infrastructures systèmes.

## 5. Programme minuté

La demi-journée se déroule de 9h00 à 12h30. Elle s'achève avant la pause
déjeuner de 12h30 à 13h30 ; aucune séquence n'est programmée l'après-midi.

| Horaire | Séquence | Contenu |
|---|---|---|
| 9h00 - 10h30 | Active Directory | Annuaire et centralisation ; contrôleur de domaine, fonctions, avantages et vulnérabilités ; LDAP, ports, unités d'organisation, objets et attributs ; questions "Vérifier ses acquis" |
| 10h30 - 11h30 | La résolution de noms : DNS | Besoin de résolution de noms ; NetBIOS et ses limites ; hiérarchie et composants DNS ; déroulement d'une requête ; `nslookup` ; questions "Vérifier ses acquis" |
| 11h30 - 12h30 | DHCP | Composants ; échange DORA ; bail et renouvellement ; `ipconfig /release` et `ipconfig /renew` ; questions "Vérifier ses acquis" |
| **Total** | | **3 h 30** |

## 6. Méthodes pédagogiques

Le module suit trois chapitres successifs. Chaque chapitre annonce ses
objectifs, expose les notions avec des tableaux comparatifs et des schémas,
puis propose des questions de vérification des acquis avec leur correction.
Les commandes de diagnostic sont présentées dans leur contexte d'utilisation.

Un formateur ou une formatrice anime le module. Selon le mode retenu, il ou
elle intervient en présentiel, à distance, ou selon une combinaison des deux.

## 7. Moyens

Le support de cours est rédigé en Markdown. Il comprend un sommaire, trois
chapitres (Active Directory, La résolution de noms : DNS, DHCP), des schémas
Mermaid et des exemples de commandes Windows.

La formation peut se dérouler en présentiel, à distance ou en mode mixte. Un
formateur ou une formatrice accompagne les apprenants pendant le déroulé.

## 8. Modalités d'évaluation

L'évaluation est formative : chaque chapitre se termine par des questions
"Vérifier ses acquis", suivies de leur correction. Le support ne comporte pas
d'épreuve certificative ; la certification des blocs relève des épreuves
officielles des titres, définies par France Compétences.

## 9. Accessibilité

Le support est rédigé en Markdown : texte sélectionnable, structuré en titres,
listes et tableaux, compatible avec les lecteurs d'écran. Les schémas Mermaid
sont accompagnés, dans le texte, des étapes ou des listes qui en portent
l'information.

La formation peut se dérouler en présentiel, à distance ou en mode mixte, ce
qui permet d'adapter les conditions de suivi. Les aménagements individuels
sont examinés avec l'organisme de formation.

## 10. Ressources

Le sommaire du cours présente le parcours en trois étapes et les objectifs
généraux du module.

- **Active Directory.** Le chapitre explique ce que centralise Active
  Directory, l'intérêt d'un annuaire, le rôle et les vulnérabilités du
  contrôleur de domaine, puis le protocole LDAP, ses ports et le contenu de
  l'annuaire (unités d'organisation, objets, attributs).
  Portée pédagogique : il porte les objectifs 1 "Expliquer le rôle d'Active
  Directory et l'intérêt d'un annuaire centralisé", 2 "Décrire les fonctions,
  les avantages et les vulnérabilités d'un contrôleur de domaine" et 3
  "Présenter le protocole LDAP et le contenu de l'annuaire".

- **La résolution de noms : DNS.** Le chapitre part du besoin de résolution de
  noms, montre les limites de NetBIOS, puis décrit la hiérarchie DNS, ses
  composants, le déroulement d'une requête et l'usage de `nslookup`.
  Portée pédagogique : il porte l'objectif 4 "Expliquer la résolution de noms,
  de NetBIOS à DNS, et le fonctionnement d'une requête DNS".

- **DHCP.** Le chapitre présente les composants d'un système DHCP, l'échange
  DORA, la notion de bail et son renouvellement, avec `ipconfig /release` et
  `ipconfig /renew`.
  Portée pédagogique : il porte l'objectif 5 "Décrire l'échange DHCP (DORA) et
  la notion de bail".

## 11. Mise à jour

Ce syllabus a été mis à jour le 7 décembre 2026. Il correspond à la version
v1.0.4 du cours Active Directory, DNS et DHCP. Le référentiel RNCP a été
consulté le 7 décembre 2026 : fiches
https://www.francecompetences.fr/recherche/rncp/42463/ et
https://www.francecompetences.fr/recherche/rncp/37680/.
