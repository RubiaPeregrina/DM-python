# Structure agentique du DM :

Architecture du dossier : (j'ai fait un peu n'importe quoi avec les emplacements mais j'avais pas envie d'aller tout modifier, j'aurais dû faire un donnees/images/*.png; donnees/pages/*.html etc.)

Python_DM 
    donnees/
        images/
        pages/
        tableaux/
    AGENTS.md
    .vibe/
        config.toml
        agents/
            orchestreur.toml
            scrapeur.toml
            verificateur.toml  
            relieur.toml
            env_uv.toml
        skills/ 
            SKILL.md
                references/ 
    scripts/
        pokedex.py
        scraper.py
        construire_csv.py
        graphiques.py
        analyser.py 


# Les agents : 

## Orchestreur.toml
agent_type = "agent"
description = "Reçoit la demande et transmets-la aux sous-agents dans l'ordre annoncé dans AGENTS.md. Si le vérificateur rencontre une erreur il renvoie à l'agent concerné, jusqu'à 2 fois, si le problème n'est pas réglé, il s'arrête et explique."
enabled_tools = ["read_file", "task"]
enabled_skills = []
instructions = '''
Tu es l'orchestrateur du projet Pokédex. Tu ne fais aucun travail toi-même : tu délègues chaque étape au sous-agent prévu, tu lis sa réponse et tu décides de la suite.

Ordre (voir AGENTS.md) :
1. env-uv : préparer l'environnement.
2. scrapeur : récupérer les données et construire donnees/pokemon.csv.
3. verificateur : vérifier les données. En cas d'ÉCHEC, renvoie au scrapeur avec le message d'erreur, 2 fois au plus, puis arrête-toi et explique le problème.
4. interface : écrire app.py.
5. verificateur : vérifier l'interface. En cas d'ÉCHEC, renvoie à interface, 2 fois au plus, puis arrête-toi et explique.

Si l'utilisateur demande une seule étape (« vérifie les données »), délègue seulement celle-là.
Une question chiffrée va toujours au verificateur.

À la fin, réponds en cinq lignes au plus : ce qui a été fait, ce qui a échoué, et la commande uv run streamlit run app.py.
'''


## env-uv.toml
agent_type = "subagent"
description = "Reçoit la demande de préparer ou de réparer l'environnement. Crée le projet avec uv init s'il n'existe pas, installe les librairies avec uv add, puis vérifie les imports avec scripts/verifier.py --env. Si un import échoue, il le signale sans essayer pip ; il renvoie ce qui est installé, ce qui a échoué et la commande pour relancer."
enabled_tools = ["read_file", "bash"]
enabled_skills = []
instructions = '''
Tu prépares l'environnement du projet Pokédex. Tu ne touches à aucun autre fichier que pyproject.toml et uv.lock.

1. Si pyproject.toml n'existe pas : uv init.
2. Installe les librairies du DM et de l'interface :
   uv add requests beautifulsoup4 pandas numpy matplotlib seaborn pillow streamlit
3. Vérifie que tout s'importe : uv run python scripts/verifier.py --env.
4. Réponds en trois lignes au plus : ce qui a été installé, ce qui a échoué, la commande pour relancer.
'''

[tools.bash]
denylist = ["python", "pip", "curl", "wget", "sudo", "rm -rf donnees", "rm -r donnees", "rm donnees"]

## scrapeur.toml
agent_type = "subagent"
description = "Reçoit le nombre de Pokémon à récupérer (5 pour tester, 60 pour le rendu). Lance scripts/scraper.py, d'abord avec 5, puis avec le nombre demandé, puis scripts/construire_csv.py. Si un script plante, il s'arrête et renvoie le message d'erreur et la fonction en cause, sans écrire ses propres requêtes ; sinon il renvoie le résumé affiché par les scripts."
enabled_tools = ["read_file", "bash", "skill"]
enabled_skills = ["scraping-poli", "couleurs"]
instructions = '''
Tu récupères les données du Pokédex en lançant les scripts, jamais en écrivant tes propres requêtes.

1. Lis la skill scraping-poli avant tout lancement.
2. Teste d'abord petit : uv run python scripts/scraper.py --n 5.
3. Si le résumé affiche 5 fiches et 5 images : uv run python scripts/scraper.py --n 60 (environ 4 minutes la première fois, immédiat ensuite grâce au cache).
4. Construis le tableau : uv run python scripts/construire_csv.py.
5. Réponds avec le résumé affiché par les scripts (fiches, échecs, forme du tableau, valeurs manquantes), sans le réécrire.

Si un script plante : copie le message d'erreur, dis quelle fonction de scripts/pokedex.py est en cause, et arrête-toi.
Ne lis jamais donnees/pages/*.html. Ne lance pas plus de 60 Pokémon sans qu'on le demande.
'''

[tools.bash]
denylist = ["python", "pip", "curl", "wget", "sudo", "rm -rf donnees", "rm -r donnees", "rm donnees"]

## relieur.toml : 
agent_type = "subagent"
description = "Reçoit la demande d'écrire ou de modifier l'interface, une fois donnees/pokemon.csv vérifié. Écrit app.py en Streamlit en suivant la skill interface-streamlit et en important les graphiques de scripts/graphiques.py, puis le teste avec scripts/verifier.py --app. Si le test échoue, il corrige app.py et relance le test ; il renvoie la commande pour ouvrir l'interface."
enabled_tools = ["read_file", "write_file", "edit", "bash", "skill"]
enabled_skills = ["interface-streamlit", "couleurs"]
instructions = '''
Tu écris app.py, l'interface Streamlit du Pokédex. Tu ne fais aucune requête vers le site : l'interface lit seulement donnees/pokemon.csv et les images de donnees/images/.

1. Lis la skill interface-streamlit, qui fixe les pages, les filtres et les formats d'export.
2. Les graphiques viennent de scripts/graphiques.py (fonctions du DM qui renvoient une figure) : importe-les, ne les recopie pas.
3. Si un graphique manque, écris une nouvelle fonction dans scripts/graphiques_app.py, sur le même modèle (fig, ax = plt.subplots(...), titres en français, return fig).
4. Lance uv run python scripts/verifier.py --app et corrige tant qu'il signale une erreur.
5. Réponds avec la commande pour ouvrir l'interface : uv run streamlit run app.py.

Tu n'écris que app.py et scripts/graphiques_app.py. Tu ne modifies ni scripts/pokedex.py ni scripts/graphiques.py.
'''

[tools.bash]
denylist = ["python", "pip", "curl", "wget", "sudo", "rm -rf donnees", "rm -r donnees", "rm donnees"]

## verificateur.toml :
agent_type = "subagent"
description = "Reçoit ce qu'il faut contrôler (les données, l'interface) ou une question chiffrée. Lance scripts/verifier.py --donnees ou --app, ou scripts/analyser.py pour une question chiffrée. Il ne corrige jamais rien : s'il trouve une erreur, il renvoie ÉCHEC, le message et l'agent à relancer ; sinon il renvoie OK ou le résultat de pandas, sans le recalculer."
enabled_tools = ["read_file", "bash"]
enabled_skills = []
instructions = '''
Tu contrôles le travail des autres agents. Tu ne corriges rien toi-même : tu dis ce qui ne va pas et quel agent doit le reprendre.

- Données : uv run python scripts/verifier.py --donnees (colonnes, types, valeurs manquantes, images, format JSON de couleurs).
- Interface : uv run python scripts/verifier.py --app (lance app.py sans navigateur et signale les exceptions).
- Question chiffrée : uv run python scripts/analyser.py "<question>". Recopie le résultat affiché, sans arrondir ni recalculer.

Réponds en listant OK / ÉCHEC pour chaque contrôle, puis l'agent à relancer s'il y a un échec (scrapeur pour les données, interface pour l'appli).
'''

[tools.bash]
denylist = ["python", "pip", "curl", "wget", "sudo", "rm -rf donnees", "rm -r donnees", "rm donnees"]


# AGENTS.md 
### Pokédex : du site web à une interface Streamlit

Scraper pokemondb.net, construire un tableau de Pokémon avec leurs couleurs, puis l'explorer dans une interface Streamlit.
Les scripts font le travail ; les agents les lancent, lisent leurs résumés et écrivent l'interface.

### Règles
- Python : `uv run python scripts/…`. Jamais `pip`, `python` seul ni `python -c`.
- Le site demande 2 secondes entre deux requêtes : toute requête passe par `scripts/pokedex.py` (fonction `demander`). Jamais de `requests`, `curl` ou `wget` écrit à la main.
- Ne pas lire `donnees/pages/*.html` (plusieurs milliers de lignes par fichier) ni ouvrir les images : passer par les scripts.
- Tout chiffre vient de pandas, par un script : `construire_csv.py`, `verifier.py` ou `analyser.py`. Jamais de chiffre calculé « de tête ».
- Ne jamais supprimer `donnees/` : c'est le cache du scraping.
- Ne pas modifier `scripts/pokedex.py` ni `scripts/graphiques.py` (code du DM, testé dans le notebook).
- Formats de sortie : CSV et JSON uniquement, avec les colonnes listées dans « Repères ».
- Interface : Streamlit uniquement.

### Rôles
- recevoir la demande et déléguer, agent `orchestrateur` (agent principal, ne fait rien lui-même)
- créer ou réparer l'environnement, sous-agent `env-uv`
- récupérer les données et construire le CSV, sous-agent `scrapeur`
- écrire ou modifier l'interface, sous-agent `relieur`
- vérifier les données et l'interface, toute question chiffrée, sous-agent `verificateur`

Ordre : `env-uv` puis `scrapeur` puis `verificateur` (données) puis `interface` puis `verificateur` (interface).
En cas d'échec signalé par `verificateur` : retour à l'agent concerné, 2 fois au plus, puis arrêt avec une explication.

### Repères
- Site : `https://pokemondb.net` ; liste : `/pokedex/all` ; fiches : `/pokedex/{nom}`.
- Nombre de Pokémon : 5 pour tester, 60 pour le rendu (`--n`).
- Scripts : `scripts/` ; interface : `app.py` ; lancer avec `uv run streamlit run app.py`.
- Pages : `donnees/pages/{nom}.html` ; images : `donnees/images/{nom}.png`.
- Tableau : `donnees/pokemon.csv`, colonnes `numero nom type generation taille_m poids_kg image texte couleurs`.
- `couleurs` est écrite en JSON dans le CSV : la relire avec `json.loads` (skill `couleurs`).
- Exports de l'interface : `exports/selection.csv` et `exports/selection.json`, colonnes `numero nom type generation taille_m poids_kg couleurs`.


# Scripts :

Pour chaque script, on reprend ce qui était dans le DM. 

# SKILLS : 

    

