# ARTI Incidents

**Ange Yannick Odahin** · Pilotage du projet et conception fonctionnelle · [@naywayne90](https://github.com/naywayne90)

Un guichet perd sa connexion réseau. Qui prend le relais ? Quand le service a-t-il été rétabli ? Qui peut confirmer que le dossier est clos ?

J’ai piloté la réalisation de cette application pour l’Autorité de Régulation du Transport Intérieur (ARTI). Elle permet aux agents de signaler un incident, aux équipes d’organiser les interventions et aux responsables de suivre les délais et les décisions de clôture.

![Tableau de bord de démonstration avec les priorités, les derniers incidents et les décisions attendues](apercus/vue-ensemble.png)

*Interface de la version 0.26.0. Tous les dossiers et chiffres présentés ici sont fictifs.*

## Du signalement à la clôture

Sur le tableau de bord, deux dossiers illustrent la différence entre la fin d’une intervention et la clôture d’un incident.

- **Interruption du réseau au guichet** · Le dossier est classé en priorité critique. L’équipe consigne ses interventions et le système suit les échéances. En cas de non-réponse, le circuit d’urgence prévoit le passage au relais.
- **Lecteur de badges indisponible** · La résolution a été validée. L’agent peut encore confirmer le rétablissement ou contester la solution. Si les relances restent sans réponse, une personne habilitée peut examiner les preuves et motiver sa décision.

Sur ordinateur, le registre permet de filtrer les dossiers par priorité, état ou site. Sur téléphone, chaque fiche conserve la référence, l’état, la priorité et le service chargé du traitement.

<p align="center">
  <a href="apercus/registre.png"><img src="apercus/registre.png" width="72%" alt="Registre des incidents avec recherche, filtres et export CSV"></a>
  <a href="apercus/mobile.png"><img src="apercus/mobile.png" width="24.5%" alt="Vue mobile des indicateurs et des derniers dossiers"></a>
</p>

## Des indicateurs que l’on peut vérifier

Dans cet exemple, **13 dossiers** ont été reçus sur la période. Six résolutions ont été validées et cinq dossiers ont été clôturés. Le dossier du lecteur de badges explique l’écart. Les responsables peuvent examiner les dossiers autorisés derrière les indicateurs et exporter un rapport PDF.

![Pilotage par période avec ventilation par site, taux de clôture et respect des échéances](apercus/pilotage.png)

## Mon rôle dans le projet

À partir du cahier des charges, j’ai défini les priorités de développement par lots, orienté la refonte des écrans et précisé les parcours de déclaration, d’arbitrage et de connexion des agents. J’ai piloté les essais sur des comptes fictifs. Le développement et l’automatisation des tests ont été réalisés avec l’assistance de Codex.

| Choix de conception | Mise en œuvre |
| --- | --- |
| Conserver la fiabilité des rapports | Chaque déclaration garde le site sélectionné et son libellé historique, même après le changement de nom d’un bureau. |
| Protéger les dossiers confidentiels | Le serveur vérifie les droits, les mandats et les délégations avant chaque opération. |
| Suivre les incidents récurrents | Les équipes regroupent les dossiers liés et vérifient l’efficacité des actions correctives et préventives. |

**Technologies** · React, TypeScript, Node.js, Express, Appwrite, Docker et Vitest.

La version présentée a passé **310 tests automatisés** répartis dans 30 fichiers. Les captures proviennent de l’interface compilée avec un jeu de démonstration. Le code applicatif est conservé dans un dépôt privé.
