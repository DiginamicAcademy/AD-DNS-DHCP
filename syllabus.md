# Syllabus : Active Directory, DNS et DHCP

## 1. Fiche signalétique

| Rubrique | Contenu |
|---|---|
| Intitulé | Active Directory, DNS et DHCP |
| Titres visés | TSSR (RNCP42463) et AIS (RNCP37680) |
| Blocs visés | BC02 "Exploiter les éléments de l'infrastructure" (TSSR) ; BC01 "Administrer et sécuriser les infrastructures" (AIS) |
| Durée | 0,5 jour, soit 3 h 30 |
| Version du cours | v1.0.2 |
| Dépôt du cours | https://github.com/DiginamicAcademy/AD-DNS-DHCP |

## 2. Public visé

Le module s'adresse aux apprenants qui préparent :

- le titre professionnel Technicien supérieur systèmes et réseaux (TSSR,
  RNCP42463), pour le bloc BC02 "Exploiter les éléments de l'infrastructure" ;
- le titre professionnel Administrateur d'infrastructures sécurisées (AIS,
  RNCP37680), pour le bloc BC01 "Administrer et sécuriser les infrastructures".

## 3. Prérequis

- Utiliser un poste de travail Windows au quotidien.
- Connaître les notions de base d'un réseau IP : adresse, masque de
  sous-réseau et passerelle.

Aucune connaissance préalable d'Active Directory, de DNS ou de DHCP n'est
requise : le cours part des définitions.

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

## 5. Programme

Durée totale : 3 h 30.

| Séquence | Contenu | Durée |
|---|---|---|
| 1. Active Directory | Annuaire et centralisation ; contrôleur de domaine, fonctions, avantages et vulnérabilités ; LDAP, ports, unités d'organisation, objets et attributs ; questions "Vérifier ses acquis" | 1 h 30 |
| 2. DNS | Besoin de résolution de noms ; NetBIOS et ses limites ; hiérarchie et composants DNS ; déroulement d'une requête ; `nslookup` ; questions "Vérifier ses acquis" | 1 h |
| 3. DHCP | Composants ; échange DORA ; bail et renouvellement ; `ipconfig /release` et `ipconfig /renew` ; questions "Vérifier ses acquis" | 1 h |
| **Total** | | **3 h 30** |

## 6. Méthodes pédagogiques

Le module suit trois chapitres successifs. Chaque chapitre annonce ses
objectifs, expose les notions avec des tableaux comparatifs et des schémas,
puis propose des questions de vérification des acquis avec leur correction.
Les commandes de diagnostic sont présentées dans leur contexte d'utilisation.

## 7. Moyens

Support de cours en Markdown, composé du sommaire [Readme.md](Readme.md) et de
trois chapitres : [01-Active-Directory.md](01-Active-Directory.md),
[02-DNS.md](02-DNS.md) et [03-DHCP.md](03-DHCP.md). Il comprend des schémas
Mermaid et des exemples de commandes Windows.

## 8. Modalités d'évaluation

L'évaluation est formative : chaque chapitre se termine par des questions
"Vérifier ses acquis", suivies de leur correction. Le support ne comporte pas
d'épreuve certificative ; la certification des blocs relève des épreuves
officielles des titres, définies par France Compétences.

## 9. Accessibilité

Le support est rédigé en Markdown : texte sélectionnable, structuré en titres,
listes et tableaux, compatible avec les lecteurs d'écran. Les schémas Mermaid
sont accompagnés, dans le texte, des étapes ou des listes qui en portent
l'information. Les aménagements individuels sont examinés avec l'organisme de
formation.

## 10. Ressources

- Dépôt du cours public : https://github.com/DiginamicAcademy/AD-DNS-DHCP,
  version v1.0.2.
- Sommaire et chapitres : [Readme.md](Readme.md),
  [01-Active-Directory.md](01-Active-Directory.md),
  [02-DNS.md](02-DNS.md), [03-DHCP.md](03-DHCP.md).
- Fiches France Compétences :
  [RNCP42463](https://www.francecompetences.fr/recherche/rncp/42463/) et
  [RNCP37680](https://www.francecompetences.fr/recherche/rncp/37680/).

## 11. Mise à jour

Ce syllabus a été mis à jour le 2026-12-04. Il correspond à la version v1.0.2
du cours Active Directory, DNS et DHCP. Le référentiel RNCP a été consulté le
2026-12-04 : fiches
[RNCP42463](https://www.francecompetences.fr/recherche/rncp/42463/) et
[RNCP37680](https://www.francecompetences.fr/recherche/rncp/37680/).
