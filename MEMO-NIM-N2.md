# Mémo NIM – Niveau 2 Advanced

## 1. Commandes (depuis `C:\UsercubeTraining\Runtime`)

```powershell
# Export (dans un dossier autre que Conf)
./Usercube-Export-Configuration.exe -s "data source=.;Database=UsercubeTraining;Integrated Security=SSPI;Min Pool Size=10;encrypt=false;" -d "C:/UsercubeTraining/ExportedConf" --mark-for-export --mark-rolemodel-for-export

# Déploiement
.\Usercube-Deploy-Configuration.exe -s "data source=.;Database=UsercubeTraining;Min Pool Size=10;Integrated Security=SSPI;Connection Timeout=60;encrypt=false" -d "C:\UsercubeTraining\ExportedConf"

# Puis TOUJOURS redémarrer le serveur : recycler le pool IIS, ou Ctrl+C puis .\Usercube-Server.exe
```

| Option | Effet |
|---|---|
| *(aucune)* à l'export | Seulement les objets issus d'un import XML |
| `--mark-for-export` | + les objets créés dans l'UI (hors role model) |
| `--mark-rolemodel-for-export` | + le role model |
| `--export-scaffolding` / `--export-translation` | Ce que génèrent les scaffoldings / les traductions |
| `--simulate-only --dump-changes-directory X` | Simulation : produit des CSV, ne déploie rien |
| `--reset-database` | Remet la base à zéro (**jamais en PROD**) |
| `--force-cascade-delete` | Seulement si l'outil le demande, et après analyse |
| `--enable-saas-checks` | Vérifie la conformité SaaS |
| SaaS / distant | `Usercube-Login.exe` puis `--api-url https://...` |

Autres outils :
- `Usercube-Create-DatabaseViews.exe --api-url http://localhost:5000 --api-client-id Job --api-secret secret` régénère les vues `zz_`.
- `Usercube-Get-JobSteps.exe -j Job_Daily --api-url ... --api-client-id Job --api-secret secret` liste les tâches d'un job dans l'ordre.

## 2. Règles d'or de la configuration
- **Élément non marqué** : un import ne le touche jamais.
- **Élément marqué** : s'il est absent du XML déployé, il est **supprimé** en base.
- Le marquage est **définitif** et suit l'élément d'un environnement à l'autre.
- Exporter les modifications UI **avant** de redéployer du XML.
- Un domaine fonctionnel = un seul mode de gestion (XML/Git **ou** UI).
- Après un merge, ajuster `appsettings*.json` (connexions), l'URI des agents et l'authentification.

## 3. Surcharger l'IGA Core (`101.xml`)
```xml
<ModelUsage Binding="Directory_Office" Count="0" />            <!-- supprime un objet du modèle -->
<Form Identifier="X" ConsolidationMode="Merge"> ...             <!-- Merge = ajoute, Update = remplace, Delete = supprime -->
```

## 4. Authentification AD
- `appsettings.json` : commenter `TestUserStore`, puis ajouter `"ActiveDirectoryUserStore": { "Enabled": true, "AD_ACME": { "AuthenticationScheme": "AD_ACME", "Server": "localhost:6389" } }`.
- `Directory_User Login.xml` :
  - `SelectUserByIdentityQueryHandlerSetting ResourceIdentityProperty="AD_Entry:mail"` : la propriété qui doit correspondre au login saisi.
  - `AssignedProfile Profile="Administrator" User="CN=administrator,DC=acme,DC=internal"`.
  - `ProfileRuleContext ResourceType="AD_Entry_NominativeUser"` + `ProfileRule` : profil attribué automatiquement.
- Profil = actions possibles × données autorisées. Un compte peut porter un profil différent de celui d'un autre compte de la même identité.

## 5. Modèle de données
- **User** = l'identité. **UserRecord** = un poste daté (1 User → N UserRecords).
- RecordSections : `Default` (commun à tous les postes), `Contract`, `Position`.
- Créer une donnée de référence : Entity Type → propriété de navigation → Reload → synchro → RecordSection → formulaire → menu → droits → workflow → dimension.
- Droits de consultation : `<ViewTemplateAdaptable EntityType="..." Profile="HR" />`.

## 6. Workflows
Les 8 briques : **Workflow, Form, Activity, MenuItem, Aspect, AccessControlRule**, HomonymEntityLink, RecordSummaryControl.

```xml
<WorkflowEntityType EntityType="Directory_CostCenter" />
<Workflow Identifier="Directory_CostCenter_Create" VariablesType="Workflow_Directory_CostCenter">
  <Activity Identifier="Request" Template="Action" />
  <Activity Identifier="Review"  Template="Review" />
  <Activity Identifier="Persist" Template="Persist" />
</Workflow>
<WorkflowCreateEntityForm Identifier="..." EntityType="Workflow_Directory_CostCenter"
   MainProperty="Workflow_Directory_CostCenter:Directory_CostCenter"
   Activity="Directory_CostCenter_Create:Request" WorkflowRequestType="Self" HideRoles="true">
  <MainControl OutputType="TransformImport" EmbeddedForm="Base_Directory_CostCenter" />
</WorkflowCreateEntityForm>
<MenuItem Identifier="Dashboard_Directory_CostCenter_Create" Workflow="Directory_CostCenter_Create" ParentMenuItem="Dashboard_Directory" IconCode="Add" />
<AccessControlRule Identifier="..." EntityType="Workflow_Directory_CostCenter" Profile="Administrator">
  <Entry CanExecute="true" Permission="/Custom/Workflows/Directory_CostCenter_Create/Request/ActionPending" />
</AccessControlRule>
```
- Permissions : `/Custom/Workflows/<WF>/<Activité>/` suivi de `ActionPending` | `ReviewPending` | `Aborted` | `Purged`.
- Droits « My Tasks » : `/Workflows/UserActivityInstance/Query`, `/Workflows/Workflow/Query`, `/Workflows/ActivityTemplateTransition/Query` + `<WorkflowOverviewControlRules>`.
- Activités : Action, ActionWithRefine, Review, ReviewWithFeedback, Persist, PersistOnlyResources (ne déclenche pas le role model), ContinueWith.
- Raccourci : `<CreateUpdateDeleteTemplate EntityType="..." Profile="..." />` génère les 3 workflows d'un coup.
- Emplacements des MenuItem : Dashboard, Nav, Self, Reports, Top.

| Formulaire | Usage |
|---|---|
| `WorkflowCreateEntityForm` / `WorkflowEditEntityForm` | Créer / modifier une entité simple (sans record) |
| `WorkflowCreateRecordEntityForm` | Créer une ressource avec 1 record |
| `WorkflowCreateSeveralRecordsEntityForm` | Créer une ressource avec N records |
| `WorkflowUpdateRecordEntityForm` | Modifier un record |
| `WorkflowUpdateSeveralRecordsEntityForm` | Ajouter, modifier ou supprimer N records |
| `WorkflowAddRecordEntityForm` / `WorkflowAddAndEndRecordEntityForm` | Ajouter un record / clôturer un record et le remplacer |
| `WorkflowUpdateRecordEntitiesForm` | Modifier plusieurs ressources en masse |

## 7. Aspects
Structure commune : `Identifier` + `Binding` + `<PointCut Activity="WF:Activité" ActivityState="Action-Executed" Mode="Before|After"/>`

| Aspect | Rôle | Attributs clés |
|---|---|---|
| AssertValueRequired | Champ obligatoire | `Message_L1` |
| AssertValue | Validation | `Expression` (C# qui renvoie un booléen), `Message_L1` |
| BuildUniqueValue | Valeur unique | `Expression` (utilise `iteration`), `SqlCheckExpression` (`@VALUE`) ou `UnicityCheck`, `IterationsCount` |
| AddChange | Calcule ou modifie une valeur | `Expression`, `Priority` (la plus haute s'exécute en premier) |
| Notification | Envoie un email | `RazorFile_L1`, `SubjectExpression_L1`, `Recipient Type=Actor/Performer/Binding/Hardcoded/Expression/Profile` |
| InvokeScript / InvokeWorkflow | Lance un script / un workflow | |

États d'activité courants : `Action-Executed`, `Review-Approved`, `ActionWithRefine-Executed`.

## 8. Dimensions
- Usages : restreindre le périmètre d'un profil, attribuer un profil, conditionner l'attribution d'un droit.
- Numérotation en base 32 : `B0`…`B9`, `BA`…`BV`, `B10`…`B3V` (128 au maximum). Exemple : 13 = `BD`.
- Trois étapes :
  - `<Dimension Identifier="CostCenterD" ColumnMapping="13" EntityType="Directory_CostCenter"/>`
  - dans le `ContextRule`, `BD="Directory_UserRecord:CostCenter"`
  - dans le `DisplayEntityType`, `DDIsActive="true"`

## 9. Connecteurs
- **Lecture** : Connector → Connection (package) → EntityType → EntityTypeMapping → EntityAssociation (+ Mapping) → synchro.
- **Écriture** : ResourceType (source → cible) + ResourceTypeMapping (connexion) + règles.
- Lire tout ce qu'on provisionne, sinon la détection d'écarts est impossible.

| Règle | Rôle |
|---|---|
| TypeRule | Attribue le ResourceType (crée le compte) |
| CorrelationRule | Relie une ressource à son propriétaire (ex. `"U" + person.EmployeeId`) |
| ClassificationRule | Classe une ressource dans un ResourceType |
| ScalarRule | Calcule un attribut simple |
| BinaryRule | Fichier ou photo |
| NavigationRule | Lien vers une ressource fixe (ex. un groupe), sans condition |
| QueryRule | Lien calculé à partir d'attributs de la source |

Une propriété de navigation est calculée par une NavigationRule **ou** par une QueryRule, jamais par les deux.

Packages utiles :
- `Usercube.CSV` : lecture de fichiers CSV.
- `Ticket/Usercube` : provisioning manuel.
- `Usercube.FulfillWorkflow` : déclenche des workflows, avec un JSON qui associe `Added/Modified/Deleted` à un workflow.
- `Usercube.FulfillDatabase` : écrit directement dans le référentiel.

## 10. Seuils
| | Où | Par défaut |
|---|---|---|
| Synchronisation | `EntityTypeMapping` : `MaximumInserted/Updated/DeletedLines`, `MaxPercentage...` | 5 % / 100 objets, 1000 liens |
| Provisioning | `ResourceType` : `MaximumInsert/Update/Delete` + `...Percent` | 30 % |

Seuil dépassé = job bloqué. Pour forcer : Job Execution → **Resume** (taper le nom du job).

## 11. Jobs
- Chaîne : Export → PrepareSync → Synchronize → UpdateEntityPropertyExpressions → ComputeCorrelationKeys → ComputeRoleModel → GenerateProvisioningOrders → Fulfill → UpdateClassification → SetInternalUserProfiles → SendRoleModelNotifications → MaintainIndexes.
- Scaffoldings :
  - `CreateAgentSynchroComplete` génère Job_Daily, `CreateAgentSynchroIncremental` génère Job_Fast.
  - Variantes par connecteur : `CreateConnectorSynchro...`, avec `Agent` et `OpenIdIdentifier` obligatoires et `AddTask` pour insérer une tâche.
- Exclure un connecteur des jobs générés : `CompleteJob="NotUsed" IncrementalJob="NotUsed"`.
- Incrémental : `DoNotDeleteChanges=true` → `SetRecentlyModifiedFlagTask` → tâches lancées avec `dirty=true` (obligatoire en SaaS).
- Fréquence : complet 2 à 3 fois par jour, jamais en même temps que l'incrémental ; incrémental environ toutes les heures.
- Planification : `<CronTabExpression CronTab="30 20 * * 1-5" CronTimeZone="ServerTime"/>` + `"Scheduler": {"Enabled": true}`.
- Une tâche est **transactionnelle**, **idempotente** et à **responsabilité unique**.
- Pour la RH, synchroniser les référentiels **avant** les identités.

## 12. Role Model
Personne → Single Role Rule (critères / dimensions) → Single Role → NavigationRule → droit technique.
- Single Role : nom fonctionnel compréhensible, atomique, rangé dans une Category.
- Role Naming Convention : génère les rôles et les règles de navigation en masse, puis lancer le job « Apply Naming Conventions ».
- État **Verified** = ce qui est provisionné correspond à ce qui est relu à la synchro.

## 13. Reporting
`<ReportQuery Identifier="..." Query="<squery>" ReturnedEntityType="..."/>` + `MenuItem` sous `Reports` + permission `/Custom/Reports/<Id>/View`.
Pour récupérer la squery : F12 → onglet Network → requête `?api` → onglet Payload.

## 14. Nommage
| Objet | Convention | Exemple |
|---|---|---|
| EntityType | `Connecteur_Objet` | `Directory_CostCenter` |
| MenuItem | `RacineMenu_Cible` | `Nav_Directory_CostCenter` |
| Workflow | `EntityType_Action` | `Directory_CostCenter_Create` |
| ResourceType | `Source_To_Cible` | `HR_User_To_Directory_User` |

## 15. Licences
- Éditions Starter < Pro < Enterprise.
- Power BI nécessite Data Requestor.
- Connecteurs standard inclus : AD, Entra ID, LDAP, SQL, CSV, SCIM, PowerShell, Okta, Workday…
- Connecteurs avancés, sous licence : SAP, ServiceNow, Salesforce, CyberArk, EasyVista…
