# Dictionnaire de données

## 1. France (système A)

### Table `adherents`
| Colonne | Type | Description | Exemple | Remarque |
|---|---|---|---|---|
| id_adherent| texte | 6 chiffres | 000123 | clé unique |
| id_contrat | texte | CT- + 6 chiffres | CT-004521 | clé étrangère |
| date_naissance | date | JJ/MM/AAAA | 14/03/1985 |doit être inférieur à la date d'aujourd'hui |

### Table `contrats`
| Colonne | Type | Description | Exemple | Remarque |
|---|---|---|---|---|
| id_contrat | texte | CT- + 6 chiffres | CT-004521 | clé unique |
| id_entreprise | texte | ENT- + 5 chiffres | ENT-01832 | entreprise cliente |
| niveau_garantie | texte | Essentiel/Confort/Premium | Confort |
| date_debut | date | JJ/MM/AAAA | 01/01/2025 |
| date_fin | date | JJ/MM/AAAA | 31/12/2025 | Vide si contrat en cours |
| statut | texte | actif/résilié | actif |   

### Table `remboursements`
| Colonne | Type | Description | Exemple | Remarque |
|---|---|---|---|---|
| id_remboursement | texte | RB- + 8 chiffres | RB-00091234 | clé unique |
| id_adherent | texte | 6 chiffres | 000123 | clé étrangère |
| date_soin | date | JJ/MM/AAAA | 12/03/2025 |
| date_remboursement | date | JJ/MM/AAAA | 18/03/2025 | doit être supérieur ou égal à date_soin |
| categorie_soin | texte | consultation/pharmacie/optique/dentaire | dentaire |
| montant_depense | decimal | virgule décimale | 120,00 | en euros |
| montant_remboursement | decimal | virgule decimal | 84,00 | en euros |
| statut | texte | payé/rejeté/en attente | payé |

## 2. Espagne (système B)
### Table `miembros`
| Colonne | Type | Description | Exemple | Remarque |sensibilité|
|---|---|---|---|---|---|
| DNI | texte | 8 cifras + 1 letra | 12345678A | clé primaire |attention avec l'anonymisation, c'est une donnée sensible, même pseudonimysé|
| id_contrato | texte | CT-+6 cifras | CT-004521 | clé étrangère ||
| fecha_nacimiento | date | DD-MM-AAAA |14-03-1985|debe ser inferior a la fecha de hoy|attention car nous le DNI est associé|

### Table `contratos`
| Colonne | Type | Description | Exemple | Remarque |
|---|---|---|---|---|
| id_contrato | texte | CT- +6 chiffres | CT-004521 | clé primaire |
| CIF | texte | 1 letra +7 cifras + 1 letra/cifra | A12345678 | Codigo de identificacion |
| nivel_garantia | texto | Esencial/Confort/Premium | Confort |
| fecha_inicio | date | DD-MM-AAAA | 01-01-2025|
| fecha_fin | date | DD-MM-AAAA | 31-12-2025 | vide si contrat en cours |
| estado | texte | activo/rescindido | rescindido |   

### Table `reembolsos`
| Colonne | Type | Description | Exemple | Remarque |
|---|---|---|---|---|
|id_reembolso|texte|RB- + 8 chiffres|RB-00091234|clé unique|
| DNI | texte | 8 cifras + 1 letra | 12345678A | clé étrangère |
| id_contrato | texte | CT- +6 chiffres | CT-004521 | clé étrangère |
|fecha_tratamiento|date|DD-MM-AAAA|12-03-2025|
|fecha_reembolso|date|DD-MM-AAAA|18-03-2025|doit être supérieur ou égal à fecha_tratamiento|
|categoria_tratamiento|texte|consulta/farmacia/optica/dental|
|monto_gastado|decimal|point decimal|120.00|en euros|
|porcentaje_cobertura|decimal|point decimal|0.7|Entre 0 et 1|
|estado|texte|pagado/rechazado/en espera|pagado|

## 3. Modèle commun (en anglais)

### Table `members`
| Colonne | Type | Description | Exemple | Remarque |
|---|---|---|---|---|
| member_id | texte | clé du modèle commun : `country_code` + `-` + source_member_id | ES-3fa9c1d2b7e04a58 | clé unique |
| country_code | texte | code ISO du pays source | ES | `FR` ou `ES` |
| source_member_id | texte |FR: id_adherent, ES: HMAC DNI|3fa9c1d2b7e04a58 |---|
| contract_id | texte | FR: 'country_code + id_contrat', ES: 'country_code + id_contrato' | FR-CT-004521 | clé étrangère |
| birth_date | date | date de naissance, ISO 8601 | 1985-03-14 | doit être inférieure à la date du jour |

### Table `contracts`
| Colonne | Type | Description | Exemple | Remarque |
|---|---|---|---|---|
| contract_id | texte | FR:'country_code + id_contrat', ES: 'country_code + id_contrato' | FR-CT-004521 | Primary key |
| company_id | texte | FR:'country_code'+'-'+'id_entreprise', ES: 'country_code'+'-'+'CIF' for| FR-ENT-01832 | entreprise cliente |
| guarantee_level | texte | Essential/Comfort/Premium | Comfort |
| start_date | date | AAAA-MM-DD | 2025-01-01 |
| end_date | date | AAAA-MM-DD | 2026-12-31 | empty if contract still running |
| status | texte | active/terminated | active |

### Table `claims`
| Colonne | Type | Description | Exemple | Remarque |
|---|---|---|---|---|
|claim_id|texte|ES:'country_code'+'-'+'id_reembolso','country_code'+'-'+'id_remboursement' for France|FR-RB-00091234|clé unique|
| member_id | texte | clé du modèle commun : `country_code` + `-` + identifiant source (pseudonymisé si sensible) | ES-3fa9c1d2b7e04a58 | clé étrangère |
| source_member_id | texte |FR: id_adherent, ES: HMAC DNI|3fa9c1d2b7e04a58 |---|
| country_code | texte | code ISO du pays source | ES |
| contract_id | texte | récupérer l'id du contrat français en faisant une jointure sure la table contrat.FR: 'country_code + id_contrat', ES: 'country_code + id_contrato'| FR-CT-004521 | clé etrangère |
|care_date|date|AAAA-MM-DD|2025-03-12|
|reimbursement_date|date|AAAA-MM-DD|2025-03-18|doit être supérieur ou égal à care_date|
|care_category|texte|consultation/pharmacy/optical/dental|
| expense_amount | decimal | point decimale | 120.00 | en euros |
| reimbursed_amount | decimal | point decimal round two decimal| 'montant_remboursement' for France OR 'Spend_amount*porcentaje_cobertura for Spain | vide si remboursement rejeté car un remboursement il peut ne pas y avoir de remboursement sur un soin|
|currency|text||EUR
|status|texte|paid/rejected/pending|paid|

## 4. Correspondance dans le modèle commun
| colonne | Table | France | Espagne | Transformation |
|---|---|---|---|---|
| member_id | members | id_adherent | DNI |FR : 'country_code'+'-'+'source_member_id', ES : 'country_code'+'-'+'source_member_id'|
| country_code | members |---|---|constante posée par le connecteur|
|source_member_id|members|id_adherent|HMAC DNI||
|contract_id|members|id_contrat |id_contrato |FR: 'country_code'+'-'+'id_contrat', ES : 'country_code'+'-'+'id_contrato'|
|birth_date|members|date_naissance|fecha_nacimiento|mise au format ISO YYYY-MM-DD|
|contract_id|contracts|id_contrat |id_contrato |FR: 'country_code'+'-'+'id_contrat', ES : 'country_code'+'-'+'id_contrato'|
|company_id|contracts|id_entreprise |CIF|FR: 'country_code'+'-'+'id_entreprise, ES: 'country_code'+'-'+'CIF'|
|guarantee_level|contracts|niveau_garantie |nivel_garantia |traduction des deux pour donner [Essential/Comfort/Premium] |
|start_date|contracts|date_debut |fecha_inicio |mise au format ISO YYYY-MM-DD|
|end_date|contracts|date_fin |fecha_fin |mise au format ISO YYYY-MM-DD|
|status|contracts| statut | estado |traduit dans les deux cas pour avoir dans le modèle commun [active/terminated]|
|claim_id|claims|id_remboursement |id_reembolso|FR:'country_code'+'-'+'id_remboursement', ES:'country_code'+'-'+'id_reembolso'|
|source_member_id|claims|id_adherent|HMAC DNI||
| member_id | claims | id_adherent | DNI |FR : 'country_code'+'-'+'source_member_id', ES : 'country_code'+'-'+'source_member_id'|
|country_code|claims|---|---|constante posée par le connecteur|
|contract_id|claims|id_contrat|id_contrato|FR: 'country_code'+'-'+'id_contrat', ES : 'country_code'+'-'+'id_contrato'|
|care_date|claims|date_soin|fecha_tratamiento|mise au format ISO YYYY-MM-DD|
|reimbursement_date|claims|date_remboursement|fecha_reembolso|mise au format ISO YYYY-MM-DD|
|care_category|claims|categorie_soin|categoria_tratamiento|traduction dans les deux cas pour obtenir dans le système commun [consultation/pharmacy/optical/dental]|
|expense_amount|claims|montant_depense|monto_gastado|---|
|reimbursed_amount|claims|montant_remboursement|---|FR: 'montant_remboursement', ES:'monto_gastado'*'porcentaje_cobertura' |
|currency|claims|---|---|constante posée par le connecteur|
|status|claims|statut|estado|traduit dans les deux cas pour obtenir dans le système commun [paid/rejected/pending] |

## 4.1 Les traductions de valeurs
| Champ | Valeur France | Valeur Espagne | Valeur commune |
|---|---|---|---|
|contract.guarantee_level|Essentiel|Esencial|Essential|
|contract.guarantee_level|Confort|Confort|Comfort|
|contract.guarantee_level|Premium|Premium|Premium |
|contract.status|actif|activo|active|
|contract.status|résilié|rescindido|terminated|
|claims.care_category|consultation|consulta|consultation|
|claims.care_category|pharmacie|farmacia|pharmacy|
|claims.care_category|optique|optica|optical|
|claims.care_category|dentaire|dental|dental|
|claims.status|payé|pagado|paid|
|claims.status|rejeté|rechazado|rejected|
|claims.status|en attente|en espera|pending|


## 5. Trois différences de fond
1. DNI pour l'Espagne et id_adherent pour la France :
Il faut créer une clé unique pour identifier l'adhérent et rajouter un préfixe désignant de quelle pays vient l'identifiant sinon l'on risque de se perdre si d'autres pays se joignent à la base de données. L'identifiant en source n'est pas forcément un problème, mais l'on doit préfixer la donnée au risque de se tromper plus tard.

2. Pourcentage de couverture plutôt que le montant du remboursement direct en espagne.

Pour harmoniser dans le système commun, il nous faut avoir une seule donnée, nous avons choisi le montant du remboursement, donc nous prenons le montant du remboursmeent pour la France. Pour l'Espagne, nous multiplions les dépenses associées au pourcentage de couverture pour avoir le montant du remboursement.

3. FR: Jointure avec adhérent

dans le système Français, la table 'remboursement n'a pas de id_contrat, donc il faut passer par la table contrat pour y retrouver l'id du contrat associé au membre

## 6. Relations
- members.contract_id --> contracts.contract_id (un contrat à plusieurs membres)
- claim_id.contract_id --> contracts.contract_id (un contrat peut faire l'objet de plusieurs remboursements mais un remboursement ne concerne qu'un contrat)
- `claims.member_id` → `members.member_id` (un membre a plusieurs remboursements ; un remboursement concerne un seul membre)

## 7. Gouvernance
Nous laissons le CIF espagnol tel quel, car ce numéro est publique. le DNI est pseudonymisé par HMAC avec une clé secrète, la table de correspondance a un accès restreint, et il s'agit de pseudonymisation et non d'anonymisation. Le plan est dans mon message sur le hachage.

## 8. À implémenter aux TD suivants

### Conversions de format
- Toutes les dates en `AAAA-MM-JJ` (France : `JJ/MM/AAAA`, Espagne : `JJ-MM-AAAA`)
- Montants français (`montant_depense`, `montant_remboursement`) : virgule décimale → point décimal
- Valeurs de texte en minuscules, puis traduites selon la section 4.1
- Espagne : `reimbursed_amount` = `monto_gastado` × `porcentaje_cobertura`, arrondi à 2 décimales ; vide si le statut est `rejected`

### Identifiants et gouvernance
- Espagne : pseudonymiser le DNI par HMAC-SHA256 avec une clé secrète, à l'ingestion
- Table de correspondance DNI ↔ `member_id`, en accès restreint
- France : jointure `remboursements` → `adherents` pour récupérer `id_contrat` (absent de la table source)

### Valeurs posées par le connecteur
- `country_code` : `FR` ou `ES`, selon le connecteur utilisé (et non selon le fichier)
- `currency` : `EUR`