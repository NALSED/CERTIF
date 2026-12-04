````
════════════════════════════════════════════════════════════════════
                    FONCTIONNEMENT RÉSEAU DANS KUBERNETES
════════════════════════════════════════════════════════════════════

                          [ USER / Internet ]
                                   │
                                   v
                          +------------------+
                          |   DNS externe    |  mon-site.com → IP du LB
                          +------------------+  (ou IP d'un nœud en lab)
                                   │
                                   v
                          +------------------+
                          |        LB        |  (externe au cluster,
                          +--------+---------+   facultatif)
                                   │  répartit vers n'importe quel nœud
          +------------------------+------------------------+
          v                        v                        v
    +-----------+            +-----------+            +-----------+
    |  Node 1   |            |  Node 2   |            |  Node 3   |
    |  :32000   |            |  :32000   |            |  :32000   |
    +-----+-----+            +-----+-----+            +-----+-----+
          │                        │                        │
          +------------------------+------------------------+
                                   │
             (Service NodePort du controller, ouvert sur TOUS les nœuds)
                                   │
                                   v
                    +----------------------------+            +------------+
                    |     Ingress Controller     |<-- watch --| API server |
                    |         (= un Pod)         |            |  (+ etcd)  |
                    |  applique les objets       |            +------------+
                    |  Ingress (host / path)     |
                    +--------------+-------------+
                                   │  route selon host/path vers les Services
                                   v
════════════════════════ COUCHE SERVICE (virtuelle) ═══════════════════════
                                   │
                        +----------+----------+
                        v                     v
                 +--------------+       +--------------+
                 | Service      |       | Service      |
                 | ClusterIP    |       | ClusterIP    |
                 | 10.96.0.5    |       | 10.96.0.8    |
                 +------+-------+       +------+-------+
                        │                      │
         ┌──────────────┘                      │
         │   nom DNS (interne) construit par CoreDNS :
         │   <name>.<namespace>.svc.cluster.local
         │
         v
  +----------------+
  |    CoreDNS     |------ watch (Service créé / supprimé) ------> API server
  | (DNS interne)  |
  +----------------+
         ^
         │ résolution "mon-service" → 10.96.0.5 (par les Pods du cluster)
         │
    (toujours stable, même si les Pods changent)

════════════════ SELECTOR → ENDPOINTS (dynamique) ════════════════════════

   Service.spec.selector: app=web
         │
         v
   +--------------+        watch des labels des Pods
   |  Endpoints   |<-------------------------------------+
   |  Controller  |                                      |
   +------+-------+                                      |
          │  met à jour la liste des IP réelles          |
          v                                              |
   +------------------------------+                      |
   | Endpoints / EndpointSlices   |                      |
   | de "mon-service"             |                      |
   | 172.16.1.2:80                |                      |
   | 172.16.1.3:80                |                      |
   +--------------+---------------+                      |
                  │                                      |
                  ├──► Ingress Controller : lit ces IP et envoie la requête
                  │    DIRECTEMENT au Pod (sans passer par le ClusterIP)
                  │                                      |
                  └──► kube-proxy (sur chaque nœud, iptables/IPVS) :
                       redirige ClusterIP → IP du Pod (trafic interne)
                                                         |
════════════════ RÉSEAU DES PODS (géré par le CNI) ═══════════════════════
                                                         |
         +----------------+-------------------+----------------+
         v                v                   v                v
   +------------+   +------------+      +------------+   +------------+
   | Pod A      |   | Pod B      |      | Pod C      |   | Pod D      |
   | labels:    |   | labels:    |      | labels:    |   | labels:    |
   | app=web    |   | app=web    |      | app=db     |   | app=db     |
   | IP:        |   | IP:        |      | IP:        |   | IP:        |
   | 172.16.1.2 |   | 172.16.1.3 |      | 172.16.2.4 |   | 172.16.2.5 |
   +------------+   +------------+      +------------+   +------------+
         ^                ^                   ^                ^
         +----------------+-------------------+----------------+
                                    │
                 CNI (Calico/Flannel/Cilium) attribue les IP,
                 assure la connectivité Pod ↔ Pod sur tout le cluster
                 (peu importe le nœud physique)

════════════════════════════════════════════════════════════════════
 RÉCAPITULATIF — ce qui est STABLE vs ce qui CHANGE
════════════════════════════════════════════════════════════════════
 STABLE  : nom du Service, ClusterIP, nom DNS, labels des Pods
 CHANGE  : IP des Pods, nom des Pods (si Deployment/ReplicaSet)
 LIEN    : labels (selector) relient Service ↔ Pods, peu importe
           leur IP ou leur nom du moment
════════════════════════════════════════════════════════════════════
````
