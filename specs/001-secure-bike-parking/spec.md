# Feature Specification: Taskify — Garage à vélos sécurisé

**Feature Branch**: `main` (branche courante ; aucune branche dédiée créée)

**Created**: 2026-12-08

**Status**: Draft

**Input**: User description: « Développer RoToile pour un concours de développement IA en équipe de 3 heures : permettre à des voyageurs disposant d’un compte d’utiliser des garages à vélos sécurisés en gare, avec réservation immédiate ou anticipée, paiement et avantages tarifaires SNCF, puis des améliorations libres. Produire également l’expression de besoins et la liste des tickets réalisés, un dépôt avec CI, une démonstration et un retour d’expérience sur le travail en équipe et l’usage de l’IA. »

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Garer et récupérer son vélo (Priority: P1)

Un utilisateur ayant un compte se connecte, choisit une gare et demande une place. Le système lui attribue une place libre et lui en indique le numéro. À la fin du stationnement, l’utilisateur retrouve son emplacement et le libère.

**Why this priority**: C’est le service de base qui permet de stationner et de récupérer un vélo dans un garage sécurisé.

**Independent Test**: Avec un compte et une gare ayant des places libres, effectuer un dépôt puis un retrait et vérifier que la place est attribuée une seule fois puis redevient disponible.

**Acceptance Scenarios**:

1. **Given** un utilisateur connecté et une place disponible dans la gare choisie, **When** il demande une place, **Then** le système lui attribue un emplacement libre et affiche son numéro.
2. **Given** un utilisateur connecté et un garage complet, **When** il demande une place, **Then** le système n’attribue aucun emplacement et indique qu’il n’y a plus de place.
3. **Given** un emplacement occupé par le vélo de l’utilisateur, **When** celui-ci le sélectionne pour le récupérer, **Then** l’emplacement est libéré dans le parcours de base de l’itération 1.
4. **Given** un emplacement associé à un autre utilisateur, **When** l’utilisateur connecté tente de le récupérer, **Then** l’accès est refusé et l’emplacement reste occupé.
5. **Given** une personne non authentifiée, **When** elle demande une place ou tente un retrait, **Then** le système refuse l’opération et ne révèle pas les informations du stationnement.
6. **Given** une gare ou une date invalide, **When** l’utilisateur soumet sa demande, **Then** le système la rejette sans attribuer d’emplacement et explique l’erreur.
7. **Given** une seule place restante et plusieurs demandes simultanées, **When** elles sont traitées, **Then** une seule demande obtient la place.

---

### User Story 2 - Réserver une place à l’avance (Priority: P1)

Un utilisateur connecté choisit une gare et une date future. Le système vérifie les disponibilités pour cette date, réserve une place et affiche son numéro ainsi que la date.

**Why this priority**: La réservation anticipée fait partie du cas de base et permet à l’utilisateur de préparer son trajet.

**Independent Test**: Réserver une place pour une date future dans une gare disponible, puis vérifier que la confirmation indique la gare, la date et l’emplacement.

**Acceptance Scenarios**:

1. **Given** une date future et une place disponible à cette date, **When** l’utilisateur réserve dans une gare, **Then** une place est réservée pour cette date et son numéro est affiché.
2. **Given** une date future où toutes les places sont réservées, **When** l’utilisateur demande une place, **Then** aucune réservation n’est créée et l’indisponibilité est expliquée.
3. **Given** une réservation existante à une date donnée, **When** un utilisateur réserve une place pour une autre date où la capacité le permet, **Then** la réservation de cette autre date n’est pas bloquée par la première.

---

### User Story 3 - Payer le stationnement avant le retrait (Priority: P2)

Lorsqu’il récupère son vélo, l’utilisateur voit le montant calculé selon le nombre d’heures entamées et suit un parcours de paiement simulé. La place n’est libérée qu’après un paiement réussi.

**Why this priority**: Le paiement enrichit le service de base sans permettre qu’un retrait facturable libère la place avant la confirmation du paiement.

**Independent Test**: Simuler un paiement réussi puis un paiement échoué et vérifier respectivement la libération et le maintien de l’occupation de la place.

**Acceptance Scenarios**:

1. **Given** un stationnement terminé et un tarif horaire configuré, **When** l’utilisateur commence le retrait, **Then** le système affiche un montant calculé en facturant chaque heure entamée.
2. **Given** le montant affiché, **When** le paiement simulé réussit, **Then** le retrait est confirmé et la place devient disponible.
3. **Given** le montant affiché, **When** le paiement simulé échoue ou est abandonné, **Then** aucun retrait n’est confirmé et la place reste occupée par l’utilisateur.

---

### User Story 4 - Appliquer les conditions tarifaires du voyage (Priority: P2)

Au retrait, le système vérifie les données de voyage administrées pour l’exercice. Un billet aller-retour au départ de la gare concernée le jour du retrait ouvre droit au tarif réduit. Un stationnement couvrant des jours calendaires supplémentaires entraîne la majoration définie.

**Why this priority**: Les voyageurs qui combinent vélo et train bénéficient du partenariat prévu, tandis que les séjours prolongés sont tarifés de manière prévisible.

**Independent Test**: Comparer des devis avec et sans billet éligible, puis avec zéro, un et plusieurs jours calendaires supplémentaires.

**Acceptance Scenarios**:

1. **Given** des données confirmant un billet aller-retour au départ de la gare du stationnement le jour du retrait, **When** le devis est calculé, **Then** la réduction de 50 % est appliquée au montant horaire de base.
2. **Given** aucune donnée de voyage éligible pour cette gare et cette date, **When** le devis est calculé, **Then** le tarif normal est appliqué et le parcours de retrait continue.
3. **Given** un retrait après un ou plusieurs jours calendaires supplémentaires, **When** le devis est affiché, **Then** la majoration correspondante est visible avant le paiement.
4. **Given** un devis avec réduction ou majoration, **When** l’utilisateur le consulte, **Then** le montant horaire, la réduction éventuelle, la majoration éventuelle et le total sont présentés clairement.
5. **Given** un membre de l’équipe habilité à administrer les données de voyage, **When** il ajoute ou met à jour une donnée de démonstration, **Then** elle est utilisée pour les prochains devis ; une personne non habilitée ne peut pas la modifier.

---

### User Story 5 - Voir les disponibilités et son historique (Priority: P3)

L’utilisateur peut consulter le nombre de places restantes pour une gare et une date, puis retrouver ses stationnements et les montants associés dans son historique.

**Why this priority**: Ces améliorations facilitent la planification et donnent de la visibilité sur les usages, tout en restant réalisables dans l’itération libre.

**Independent Test**: Consulter les disponibilités avant et après une réservation, puis vérifier que l’historique reflète les stationnements et paiements de l’utilisateur.

**Acceptance Scenarios**:

1. **Given** une gare et une date choisies, **When** l’utilisateur consulte les disponibilités, **Then** le nombre affiché correspond aux places encore réservables.
2. **Given** un utilisateur ayant des stationnements antérieurs, **When** il consulte son historique, **Then** seules ses propres opérations sont affichées avec leur date et leur montant lorsqu’il existe.

### Edge Cases

- Deux demandes simultanées pour la dernière place ne doivent pas attribuer le même emplacement.
- Une gare ou une date absente, invalide ou passée pour une réservation anticipée est refusée avec un message compréhensible.
- Un utilisateur ne peut ni consulter ni libérer le stationnement d’un autre utilisateur.
- La durée exacte d’un nombre entier d’heures ne doit pas être arrondie à l’heure suivante ; toute fraction d’heure supplémentaire compte comme une heure entamée.
- Une absence de données de voyage ou une indisponibilité du service de données ne doit pas empêcher le retrait au tarif normal.
- La date locale de la gare détermine le nombre de jours calendaires supplémentaires.
- Un paiement échoué, annulé ou interrompu ne libère jamais l’emplacement.
- Une demande répétée après une réponse incertaine ne doit pas créer plusieurs réservations ou paiements pour le même vélo et le même emplacement.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Le système MUST réserver l’accès aux garages aux utilisateurs authentifiés disposant d’un compte.
- **FR-002**: Le système MUST valider chaque saisie utilisateur avant de l’utiliser et rejeter les valeurs invalides avec un message compréhensible.
- **FR-003**: L’utilisateur MUST pouvoir choisir une gare et demander une place pour un stationnement immédiat.
- **FR-004**: Le système MUST attribuer une place disponible sans jamais l’attribuer simultanément à deux stationnements ou réservations qui se chevauchent.
- **FR-005**: Le système MUST communiquer à l’utilisateur la gare, la date et le numéro de l’emplacement attribué.
- **FR-006**: L’utilisateur MUST pouvoir sélectionner uniquement un stationnement qui lui appartient pour récupérer son vélo.
- **FR-007**: Le système MUST libérer un emplacement après un retrait autorisé ; à partir de l’itération 2, il MUST attendre la réussite du paiement avant de le libérer.
- **FR-008**: L’utilisateur MUST pouvoir réserver une place dans une gare pour une date future, sous réserve de disponibilité à cette date.
- **FR-009**: Si aucune place n’est disponible, le système MUST refuser l’attribution ou la réservation et en informer l’utilisateur sans créer de réservation fictive.
- **FR-010**: À la récupération, le système MUST calculer et afficher un devis fondé sur le tarif horaire configuré et le nombre d’heures entamées.
- **FR-011**: Le parcours de paiement MUST être simulé pour l’exercice ; un paiement réussi autorise le retrait et tout échec ou abandon conserve l’emplacement occupé.
- **FR-012**: Le système MUST vérifier auprès d’un service distinct de données de voyage si l’utilisateur dispose d’un billet aller-retour au départ de la gare concernée le jour du retrait.
- **FR-013**: Le système MUST appliquer la réduction de 50 % au montant horaire de base lorsqu’un billet aller-retour éligible est confirmé ; l’absence de correspondance applique le tarif normal.
- **FR-014**: Le système MUST majorer le montant de 20 % du montant horaire de base après réduction, pour chaque jour calendaire supplémentaire de stationnement.
- **FR-015**: Le système MUST présenter le détail du calcul et son total avant de lancer le paiement.
- **FR-016**: Pour l’itération 3, l’utilisateur MUST pouvoir consulter les places restantes par gare et date ainsi que son propre historique de stationnement et de paiement.
- **FR-017**: Les données de voyage de démonstration MUST pouvoir être administrées par l’équipe au moyen d’un mécanisme réservé aux personnes autorisées.

### Key Entities

- **Utilisateur**: Personne authentifiée disposant d’un compte et pouvant réserver, stationner, payer et consulter son propre historique.
- **Gare**: Lieu doté d’un garage, d’une capacité d’accueil et d’un tarif horaire.
- **Emplacement**: Place numérotée d’un garage, disponible ou affectée à une réservation ou à un stationnement pour une période donnée.
- **Réservation**: Affectation d’un emplacement à un utilisateur, une gare et une date future.
- **Stationnement**: Usage effectif d’un emplacement, avec utilisateur, gare, dates de dépôt et de retrait, et état de paiement.
- **Devis et paiement**: Détail du prix calculé, de ses réductions ou majorations, du total et du résultat du paiement simulé.
- **Donnée de voyage**: Information administrée pour l’exercice permettant de confirmer un billet aller-retour éligible à une gare et une date.
- **Historique**: Liste des stationnements et paiements associés à un utilisateur.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Au moins 90 % des participants de la démonstration terminent une réservation et identifient leur numéro d’emplacement en moins de deux minutes, sans aide.
- **SC-002**: Dans tous les essais avec une place restante et plusieurs demandes concurrentes, une seule demande obtient cette place ; les autres reçoivent une réponse d’indisponibilité.
- **SC-003**: Tous les cas de référence de tarification donnent le résultat attendu : heures entamées, tarif réduit, un ou plusieurs jours supplémentaires, et combinaison de ces règles.
- **SC-004**: Dans tous les essais de paiement échoué ou d’accès au stationnement d’un autre utilisateur, aucun vélo n’est retiré et aucun emplacement occupé n’est libéré.
- **SC-005**: Après chaque réservation ou retrait réussi de la démonstration, le nombre de places restantes et l’historique affichés correspondent à l’état constaté du garage et du compte.
- **SC-006**: Le dépôt et son contrôle automatisé fournissent un résultat consultable pour les changements présentés à l’équipe.
- **SC-007**: La présentation finale comprend une démonstration, la liste des fonctionnalités réalisées et les réponses aux quatre questions de retour d’expérience.

## Assumptions

- Les comptes utilisateurs et les gares existent déjà ; la création de compte et la récupération de mot de passe ne font pas partie de cette version.
- Chaque gare possède une capacité connue et un tarif horaire en euros configuré par l’équipe ; le montant exact est choisi avant la démonstration.
- Le montant horaire de base est le tarif multiplié par le nombre d’heures entamées. Le tarif est réduit de 50 % lorsqu’un billet aller-retour éligible est confirmé. La majoration ajoute 20 % du montant horaire après réduction par jour calendaire supplémentaire ; les pourcentages ne sont pas composés. Le total est arrondi au centime.
- Un jour supplémentaire est déterminé par la différence entre les dates locales de dépôt et de retrait à la gare ; un retrait le jour du dépôt n’ajoute aucune majoration.
- Les données de voyage sont des données de démonstration administrées par l’équipe, et non une connexion réelle à un service de réservation ferroviaire. Si elles sont absentes ou indisponibles, le tarif normal s’applique.
- Le paiement est une simulation sans prélèvement réel.
- Une réservation anticipée concerne une date calendaire et bloque une place pour cette date ; la modification et l’annulation de réservation ne sont pas incluses.
- Pour l’itération 3, le périmètre retenu comprend le nombre de places restantes et l’historique. La carte, les casiers et le couplage d’abonnements restent des pistes ultérieures.
- Le travail est limité à trois heures. Les itérations 1 et 2 constituent le périmètre fonctionnel prioritaire ; le périmètre de l’itération 3 est réduit aux améliorations retenues par l’équipe.

## Livrables de l’exercice

- L’expression de besoins et la liste priorisée des fonctionnalités indiquent pour chacune son état réel : réalisée, partiellement réalisée ou non réalisée.
- Le dépôt et l’intégration continue communiquent un résultat consultable, conformément au dépôt de référence communiqué pour l’exercice : <https://gitlab.socrate.vsct.fr/ritmx/technical-stream/iackathon>.
- La démonstration présente les parcours effectivement réalisés et signale les limites ou éléments simulés.
- Le retour d’expérience répond aux quatre questions : répartition du travail en équipe ; contexte et règles communes donnés aux agents IA ; cohérence entre besoin et résultat (moins, plus ou conforme) ; changements proposés avec davantage de temps.
