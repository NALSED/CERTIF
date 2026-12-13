## `-0-` Autocompletion `Bash` `helm` 
[https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#enable-kubectl-autocompletion](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#enable-kubectl-autocompletion)
````
alias k=kubectl
alias kg='kubectl get'
export do='--dry-run=client -o yaml'

source <(kubectl completion bash)
source <(kubectl completion helm)
complete -o default -F __start_kubectl k
````


---

## `-1-` Cluster Node Upgrade

Dans la doc utiliser `Upgrading kubadm clusters`

---

## `-2-` !!! EDITION DE CONFIGURATION !!!
- Un bon reflexe à prendre tout de suite

=== COMBO ===

-1-
````
COMMANDE --dry-run=client -o yaml > fichier.yaml
````

-2-
````
kubectl apply -f fichier.yaml
````

## `-3-` Pour voir ce que est disponible sur l'API
````
kubectl api-resources 
````

## `-4-` COMMANDE AIDE

- **--help**, utilisable a la fin d'une commande ou l'on ne trouve plus la syntaxe ou les options
=== Exemlple ===
````
kubectl create --help
````

- **kubectl api-resources** donne toutes les resources api d'un cluster k8s

## `-5-` Filter Sortie
- filtre sur les champs de l'objet k8s (métadonnées, état)
````
--field-selector
````

## `-6-` trouver le / les ingress controler
````
kubectl get ingressclass
````

## `-7-` Ne pas avoir a copier coller le jour de l'exam
````
cat > gateway.yaml <<'EOF'
(Ctrl+Shift+V ici)
EOF
````
