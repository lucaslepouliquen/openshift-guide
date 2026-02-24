# OpenShift — Guide de Référence Complet

> **OpenShift** est la plateforme Kubernetes enterprise de Red Hat. Elle étend Kubernetes avec des fonctionnalités supplémentaires : gestion des builds, des images, des routes, et une sécurité renforcée (SCC, SCCs).

---

## Table des matières

1. [Concepts clés](#concepts-clés)
2. [Connexion & Contexte](#connexion--contexte)
3. [Namespaces & Projets](#namespaces--projets)
4. [Pods & Workloads](#pods--workloads)
5. [Deployments & DeploymentConfigs](#deployments--deploymentconfigs)
6. [Services & Routes](#services--routes)
7. [ConfigMaps & Secrets](#configmaps--secrets)
8. [Builds & ImageStreams](#builds--imagestreams)
9. [RBAC & Sécurité](#rbac--sécurité)
10. [Nodes & Cluster Admin](#nodes--cluster-admin)
11. [Stockage (PVC/PV)](#stockage-pvcpv)
12. [Monitoring & Troubleshooting](#monitoring--troubleshooting)
13. [Objets spécifiques OpenShift vs Kubernetes](#objets-spécifiques-openshift-vs-kubernetes)
14. [Tips & Bonnes pratiques](#tips--bonnes-pratiques)

---

## Concepts clés

| Concept | Description |
|---|---|
| **Project** | Namespace OpenShift avec métadonnées supplémentaires |
| **Route** | Équivalent OpenShift d'un Ingress Kubernetes |
| **DeploymentConfig (DC)** | Objet de déploiement historique OpenShift (déprecié en OCP 4.x) |
| **BuildConfig** | Pipeline de build d'image intégré |
| **ImageStream** | Abstraction pour gérer et suivre les images de conteneurs |
| **SCC** | Security Context Constraints — contrôle les permissions des pods |
| **Operator** | Mécanisme de gestion du cycle de vie des applications complexes |

---

## Connexion & Contexte

```bash
# Connexion
oc login https://<cluster-url>
oc login https://<cluster-url> --token=<token>
oc login -u <user> -p <password>

# Informations de contexte
oc whoami
oc whoami --show-server
oc whoami --show-token

# Gestion des contextes
oc config get-contexts
oc config use-context <context>
oc config current-context
oc config view

# Déconnexion
oc logout
```

---

## Namespaces & Projets

```bash
# Lister
oc get projects
oc get namespaces

# Changer de projet courant
oc project <nom-projet>
oc project               # Afficher le projet courant

# Créer / Supprimer
oc new-project <nom> --description="Description" --display-name="Nom Affiché"
oc delete project <nom>

# Voir les ressources d'un namespace
oc get all -n <namespace>
```

---

## Pods & Workloads

```bash
# Lister les pods
oc get pods
oc get pods -n <namespace>
oc get pods -A                          # Tous les namespaces
oc get pods -o wide                     # Avec IP et node
oc get pods -l app=<label>              # Filtrer par label
oc get pods --field-selector=status.phase=Running

# Détails
oc describe pod <pod> -n <ns>
oc get pod <pod> -o yaml

# Logs
oc logs <pod>
oc logs <pod> -c <container>            # Container spécifique
oc logs <pod> -f                        # Follow (stream)
oc logs <pod> --previous                # Logs du container précédent

# Exec
oc exec -it <pod> -- /bin/bash
oc exec -it <pod> -c <container> -- /bin/sh

# Copie de fichiers
oc cp <pod>:/chemin/fichier ./local
oc cp ./local <pod>:/chemin/fichier

# Suppression
oc delete pod <pod>
oc delete pod <pod> --grace-period=0 --force    # Force kill
oc delete pods --all -n <ns>
```

---

## Deployments & DeploymentConfigs

```bash
# Lister
oc get deployments
oc get dc                               # DeploymentConfigs (legacy)

# Détails
oc describe deployment <name>
oc rollout status deployment/<name>

# Rollout
oc rollout restart deployment/<name>
oc rollout undo deployment/<name>
oc rollout history deployment/<name>
oc rollout pause deployment/<name>
oc rollout resume deployment/<name>

# Scaling
oc scale deployment/<name> --replicas=3
oc autoscale deployment/<name> --min=2 --max=10 --cpu-percent=80

# Mise à jour d'image
oc set image deployment/<name> <container>=<image>:<tag>

# Édition directe
oc edit deployment/<name>

# DeploymentConfig (OCP 3.x / legacy)
oc rollout latest dc/<name>
oc rollout cancel dc/<name>
```

---

## Services & Routes

```bash
# Services
oc get svc
oc describe svc <name>
oc expose deployment/<name> --port=8080

# Routes (spécifique OpenShift)
oc get routes
oc describe route <name>

# Créer une route depuis un service
oc expose svc/<service-name>
oc expose svc/<service-name> --hostname=mon-app.apps.cluster.com

# Route HTTPS avec TLS edge
oc create route edge <name> \
  --service=<svc> \
  --cert=tls.crt \
  --key=tls.key \
  --hostname=mon-app.apps.cluster.com

# Port-forward (debug local)
oc port-forward pod/<pod> 8080:8080
oc port-forward svc/<svc> 8080:80
```

---

## ConfigMaps & Secrets

```bash
# ConfigMaps
oc get cm
oc describe cm <name>
oc create cm <name> --from-literal=KEY=value
oc create cm <name> --from-file=<fichier>
oc create cm <name> --from-env-file=<fichier.env>

# Secrets
oc get secrets
oc describe secret <name>

# Créer un secret
oc create secret generic <name> --from-literal=password=motdepasse
oc create secret generic <name> --from-file=<fichier>
oc create secret docker-registry <name> \
  --docker-server=<registry> \
  --docker-username=<user> \
  --docker-password=<pass>

# Décoder un secret
oc get secret <name> -o jsonpath='{.data.<key>}' | base64 -d

# Lier un secret à un service account
oc secrets link <service-account> <secret> --for=pull
```

---

## Builds & ImageStreams

```bash
# BuildConfigs
oc get bc
oc describe bc <name>
oc start-build <buildconfig>
oc start-build <bc> --from-file=./Dockerfile
oc cancel-build <build-name>
oc logs build/<build-name> -f

# Builds
oc get builds
oc describe build <name>

# ImageStreams
oc get is
oc get imagestream
oc describe is <name>

# Importer une image externe
oc import-image <stream-name> \
  --from=<registry/image:tag> \
  --confirm

# Tagger une image
oc tag <source>:<tag> <imagestream>:<nouveau-tag>

# New-app (déploiement rapide)
oc new-app <image> --name=<app-name>
oc new-app <git-url> --name=<app-name>
oc new-app <template> -p PARAM=value
```

---

## RBAC & Sécurité

```bash
# Rôles et bindings
oc get roles -n <ns>
oc get rolebindings -n <ns>
oc get clusterroles
oc get clusterrolebindings

# Assigner un rôle
oc adm policy add-role-to-user <role> <user> -n <ns>
oc adm policy remove-role-from-user <role> <user> -n <ns>
oc adm policy add-cluster-role-to-user cluster-admin <user>

# Service Accounts
oc get sa
oc create sa <name>
oc adm policy add-role-to-user <role> -z <service-account> -n <ns>

# Security Context Constraints (SCC) — spécifique OpenShift
oc get scc
oc describe scc <name>
oc adm policy add-scc-to-user anyuid -z <service-account> -n <ns>
oc adm policy add-scc-to-group anyuid system:authenticated

# Vérifier les permissions
oc auth can-i get pods -n <ns>
oc auth can-i --list -n <ns>
```

---

## Nodes & Cluster Admin

```bash
# Nodes
oc get nodes
oc get nodes -o wide
oc describe node <node>

# Ressources des nodes
oc adm top nodes
oc adm top pods -n <ns>

# Cordon / Uncordon
oc adm cordon <node>             # Marquer non-schedulable
oc adm uncordon <node>

# Drain
oc adm drain <node> \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --force

# Debug sur un node
oc debug node/<node-name>
# Dans le shell de debug :
chroot /host
crictl ps                        # Lister les containers (runtime)

# Machine Config (OCP 4.x)
oc get mc
oc get mcp                       # MachineConfigPool
oc describe mcp worker

# Operators
oc get csv -n <ns>               # ClusterServiceVersion
oc get subscriptions -A
oc get installplan -A
```

---

## Stockage (PVC/PV)

```bash
# PersistentVolumes
oc get pv
oc describe pv <name>

# PersistentVolumeClaims
oc get pvc -n <ns>
oc describe pvc <name> -n <ns>

# Créer un PVC
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mon-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: managed-premium
EOF

# StorageClasses
oc get storageclass
oc get sc
```

---

## Monitoring & Troubleshooting

```bash
# Events (très utile pour diagnostiquer)
oc get events -n <ns>
oc get events -n <ns> --sort-by='.lastTimestamp'
oc get events -A --field-selector reason=BackOff

# Debug pod (clone avec modifications)
oc debug pod/<pod>
oc debug pod/<pod> --image=busybox       # Avec une autre image

# Vérifier la configuration réseau
oc exec -it <pod> -- curl http://<service>.<ns>.svc.cluster.local

# Must-gather (collecte complète pour support)
oc adm must-gather
oc adm must-gather --image=<image-specifique>

# Inspect (diagnostic cluster)
oc adm inspect <resource>/<name>

# Vérifier les certificats
oc get certificatesigningrequest
oc adm certificate approve <csr-name>

# Ressources disponibles dans le cluster
oc api-resources
oc api-resources --namespaced=true
oc explain <resource>
oc explain pod.spec.containers
```

---

## Objets spécifiques OpenShift vs Kubernetes

| Objet OpenShift | Équivalent Kubernetes | Notes |
|---|---|---|
| `Route` | `Ingress` | Plus simple, intégré au HAProxy/Router |
| `DeploymentConfig` | `Deployment` | Déprecié, préférer `Deployment` |
| `BuildConfig` | *(inexistant)* | Build natif, ou Tekton |
| `ImageStream` | *(inexistant)* | Registre interne + suivi de tags |
| `Project` | `Namespace` | Namespace + métadonnées + quotas |
| `SCC` | `PodSecurityAdmission` | Contrôle de sécurité des pods |
| `Route (passthrough)` | `Ingress (passthrough)` | TLS direct au pod |

---

## Tips & Bonnes pratiques

### Alias utiles

```bash
alias k='kubectl'
alias oc-all='oc get all,cm,secret,pvc,route -n'

# Exemple
oc-all mon-namespace
```

### Jsonpath & output formaté

```bash
# Lister les images de tous les pods
oc get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].image}{"\n"}{end}'

# IPs des pods
oc get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.podIP}{"\n"}{end}'

# Output en table personnalisée
oc get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName
```

### Patch rapide

```bash
# Modifier des replicas sans edit
oc patch deployment/<name> -p '{"spec":{"replicas":3}}'

# Ajouter un label
oc label pod <pod> env=prod

# Annoter
oc annotate pod <pod> description="Pod de test"
```

### Templates & Helm

```bash
# Templates OpenShift
oc get templates -n openshift
oc process <template> -p PARAM=value | oc apply -f -

# Helm (compatible OCP 4.x)
helm install <name> <chart> -n <namespace>
helm list -A
helm upgrade <name> <chart> --reuse-values
```

### Dry-run & diff

```bash
# Tester sans appliquer
oc apply -f manifest.yaml --dry-run=client
oc apply -f manifest.yaml --dry-run=server

# Voir les différences avant apply
oc diff -f manifest.yaml
```

---

> **Ressources officielles**
> - [Documentation Red Hat OpenShift](https://docs.openshift.com/)
> - [oc CLI Reference](https://docs.openshift.com/container-platform/latest/cli_reference/openshift_cli/developer-cli-commands.html)
> - [OpenShift GitHub](https://github.com/openshift/openshift-docs)
