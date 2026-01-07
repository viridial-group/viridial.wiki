. Vérifier la datasource Prometheus
Va sur http://VOTRE_IP:3000
Menu gauche → ⚙️ Configuration → Data sources
Vérifie qu’il y a une datasource Prometheus pointant vers http://prometheus:9090 et qu’elle est OK (bouton Save & test).
2. Importer un dashboard “Node Exporter” (CPU / RAM / disque)
Menu gauche → + Create → Import
Dans “Import via grafana.com” mets l’ID : 1860 (dashboard “Node Exporter Full” très classique)
Clique sur Load
Choisis la datasource Prometheus
Clique sur Import
Tu devrais voir immédiatement les métriques CPU / RAM / disque de ton VPS.
3. Importer un dashboard PostgreSQL
Même principe : + Create → Import
Dashboard PostgreSQL recommandé (par exemple ID 9628 ou 455)
“Load” → sélectionne la datasource Prometheus → Import
4. Importer un dashboard Redis
+ Create → Import
Dashboard Redis (par ex. ID 763 ou un des “Redis exporter” dashboards récents)
Sélectionne Prometheus comme datasource → Import