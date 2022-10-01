```mermaid
sequenceDiagram
participant Utilisateur
participant Programme

loop
Utilisateur ->> Programme : Demande infos sur la monnaie
activate Programme
Programme ->> Utilisateur : Affiche infos monnaie et illumine les pays
deactivate Programme
end

loop
Utilisateur ->> Programme : Demande infos sur le pays
activate Programme
Programme ->> Utilisateur : Illumine le pays et affiche infos de la monnaie
deactivate Programme
end
```