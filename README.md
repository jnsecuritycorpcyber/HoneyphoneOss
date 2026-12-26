HoneyPhone OSS

Modular Python Telephony Honeypot — Robocall Detection, SIP Analysis, Threat Intelligence & Remote Investigation.

HoneyPhone OSS est un honeypot téléphonique modulaire développé en Python. Il permet de collecter, analyser et corréler des métadonnées téléphoniques et réseau afin d'identifier des comportements suspects associés aux robocalls, au démarchage abusif et aux campagnes de fraude téléphonique.

Le projet repose sur quatre composants Python complémentaires :

honeyphone.py : moteur de détection des scripts de démarchage et de fraude.
honeyphone_server.py : moteur central d'analyse, enrichissement réseau, API HTTP et stockage SQLite.
sip_intercept_relay.py : collecteur SIP UDP et relais de transmission des événements.
Honeyremote : console distante d'investigation permettant aux techniciens autorisés de consulter les événements, approfondir les dossiers téléphoniques et examiner les rapports.
Important : un numéro affiché (comme +33) peut être usurpé (Caller ID spoofing). L'analyse phonenumbers, les données IP/ASN et les empreintes de connexion fournissent des indices de corrélation, mais ne constituent pas une preuve d'identité ni de localisation physique exacte.
Architecture du projet
text
                    SIP / PBX / SBC
                          |
                          v
                sip_intercept_relay.py
                  SIP UDP Collection
                          |
                          v
                 honeyphone_server.py
                    Core Engine
                          |
             +------------+------------+
             |            |            |
             v            v            v
        honeyphone.py  MaxMind       SQLite
        Script Match   GeoIP/ASN     Database
             |            |            |
             +------------+------------+
                          |
                          v
                       API HTTP
                          |
                          v
                      Honeyremote
                   Remote Investigation
                          |
             +------------+------------+
             |            |            |
             v            v            v
          Reports     Call Dossiers   Reviews
             |
             v
       Technician Analysis

1. honeyphone.py — Script Detection Engine

Ce module constitue le moteur de reconnaissance textuelle.

Fonctionnalités
DEFAULT_SCRIPTS : bibliothèque de scripts suspects prédéfinis.
normalize_text() : normalisation des transcriptions.
script_similarity() : calcul de similarité textuelle.
match_scripts() : identification des correspondances avec les scripts connus.

Le moteur utilise une comparaison floue basée sur la similarité des séquences et l'indice de Jaccard.

Il permet notamment :

La détection de scripts de démarchage.
L'identification de formulations associées à des campagnes frauduleuses.
L'utilisation de signatures personnalisées.
La conservation des correspondances détectées dans les dossiers téléphoniques.
2. honeyphone_server.py — Core Analysis Server

Le serveur central assure le traitement et la centralisation des événements.

MaxMindEnricher

Enrichissement optionnel des adresses IP avec les bases MaxMind :

Pays associé à une adresse IP.
ASN.
Organisation associée à l'ASN.
Vérification du caractère routable d'une IP.
HoneyPhoneEngine

Moteur central chargé de :

L'analyse des numéros avec phonenumbers.
La normalisation E.164.
L'extraction des URI SIP (sip:, sips:, tel:).
L'analyse des métadonnées SIP.
La détection de scripts suspects.
L'extraction d'emails, URL et numéros alternatifs.
La création d'empreintes conn_hash.
Le calcul d'un score de risque.
Indicateurs de détection

Le moteur exploite différents signaux :

Appels à sonnerie courte (≤ 2,5 secondes).
Incohérence entre indicatif téléphonique et pays IP.
Différence entre IP SIP et IP RTP.
Écart entre From et P-Asserted-Identity.
Indications STIR/SHAKEN.
Corrélation de numéros partageant un conn_hash.
Motifs d'appels répétés.
Correspondances avec les scripts suspects.

Ces éléments constituent des indicateurs de risque, et non des preuves définitives.

Base de données SQLite

La table calls conserve les événements et leurs métadonnées.

Index disponibles notamment sur :

conn_hash
caller_e164
API HTTP
Méthode	Route	Fonction
POST	/ingest	Réception et analyse d'un événement
GET	/dossier/<numero_e164>	Consultation du dossier téléphonique
Listener SIP UDP optionnel

Le serveur peut également démarrer son propre listener SIP UDP pour recevoir et analyser les messages INVITE.

3. sip_intercept_relay.py — SIP Interception Relay

Ce module assure la collecte des métadonnées SIP depuis un flux UDP accessible.

Mode capture
bash
python sip_intercept_relay.py \
  --mode capture \
  --watched-number +33939000000 \
  --bind-port 5061 \
  --ingest-url http://127.0.0.1:8787/ingest


Fonctionnalités :

Réception des datagrammes SIP UDP.
Identification des messages INVITE.
Extraction des en-têtes SIP.
Extraction de l'adresse IP SDP c=IN IP4.
Identification des informations de l'appelant.
Export des événements au format JSONL.
Transmission optionnelle au serveur central.
Mode replay
bash
python sip_intercept_relay.py \
  --mode replay \
  --watched-number +33939000000 \
  --input-jsonl captured_payloads.jsonl \
  --ingest-url http://127.0.0.1:8787/ingest


Ce mode permet de rejouer des événements enregistrés pour tester le moteur d'analyse.

Le relay collecte des métadonnées SIP et ne constitue pas un système complet d'interception audio.

4. Honeyremote — Remote Investigation & Technician Console

Honeyremote est le composant d'accès distant et d'investigation du projet.

Il est destiné aux techniciens et analystes chargés d'approfondir les données collectées par HoneyPhone.

Son objectif est de faciliter l'analyse des robocallers en permettant la consultation distante des événements, des dossiers téléphoniques et des rapports générés par le moteur central.

Fonctionnalités principales

Remote Monitoring

Consultation de l'état général du système.
Statistiques sur les appels et les scores de risque.
Surveillance des nouveaux événements.
Consultation des derniers appels enregistrés.

Call Investigation

Inspection détaillée d'un événement.
Consultation des métadonnées téléphoniques.
Examen des indicateurs de risque.
Consultation des informations de corrélation.
Analyse des dossiers associés aux numéros appelants.

Threat Analysis

Explication des scores de risque.
Consultation des correspondances avec les scripts suspects.
Identification des événements nécessitant une vérification.
Consultation de l'historique des analyses et des décisions opérateur.

Technician Review

Confirmation d'une détection.
Signalement d'un faux positif.
Conservation de l'historique des décisions.
Génération de rapports JSON.
Commandes disponibles
Commande	Fonction
status	État général du système
stats	Statistiques globales
last	Derniers événements
inspect	Inspection d'un événement
explain	Explication du score
review	Événements à examiner
confirm	Confirmation d'une détection
false-positive	Signalement d'un faux positif
history	Historique des décisions
report	Génération d'un rapport JSON
Remote Technician Investigation

Honeyremote facilite le travail des techniciens en leur permettant d'approfondir les informations disponibles sur les robocallers et leurs campagnes.

Les informations consultables peuvent notamment comprendre :

Numéros appelants et numéros alternatifs.
Métadonnées SIP.
IP source et IP média observées.
Pays et ASN estimés.
Empreintes de connexion.
Correspondances de scripts.
Indicateurs de risque.
Historique des appels.
Rapports d'analyse.

Honeyremote constitue une interface d'investigation des données collectées. Il ne donne pas, à lui seul, accès aux systèmes informatiques ou au shell des appelants.

Historique des décisions

Les décisions des opérateurs sont conservées dans operator_reviews.

Cela permet de garder une trace des validations humaines et de distinguer les détections confirmées des faux positifs.

Sécurité de l'accès distant

Honeyremote doit être utilisé dans un environnement contrôlé.

Recommandations :

Authentification individuelle des techniciens.
Contrôle d'accès basé sur les rôles.
Communications chiffrées TLS ou VPN.
Journalisation des commandes et actions.
Protection des données téléphoniques.
Restriction des accès aux seules fonctions nécessaires.
Aucun accès arbitraire au shell des systèmes tiers.
Prérequis
Python 3.10+
SQLite3
phonenumbers
Optionnel : geoip2
Optionnel : bases locales MaxMind GeoLite2 Country et ASN
Installation
bash
git clone https://github.com/jnsecuritycorpcyber/HoneyphoneOss.git

cd HoneyphoneOss

python -m venv .venv

source .venv/bin/activate

pip install phonenumbers geoip2


Sous Windows :

powershell
.venv\Scripts\activate

Configuration
bash
export GEOIP_COUNTRY_DB=/chemin/GeoLite2-Country.mmdb
export GEOIP_ASN_DB=/chemin/GeoLite2-ASN.mmdb


Les bases MaxMind sont optionnelles.

Lancement
Terminal 1 — Serveur central
bash
SIP_UDP_PORT=5060 python honeyphone_server.py

Terminal 2 — Relay SIP
bash
python sip_intercept_relay.py \
  --mode capture \
  --watched-number +33939000000 \
  --bind-port 5061 \
  --ingest-url http://127.0.0.1:8787/ingest

Terminal 3 — Honeyremote
bash
python Honeyremote


La console permet ensuite de consulter les événements, les statistiques, les dossiers et les rapports disponibles.

Consultation d'un dossier
bash
curl "http://127.0.0.1:8787/dossier/%2B33612345678"

Cas d'utilisation

HoneyPhone OSS peut être utilisé pour :

La recherche sur les robocalls.
L'analyse des campagnes de démarchage téléphonique.
La détection de comportements suspects.
L'analyse des métadonnées SIP.
La corrélation d'indicateurs réseau.
La constitution de dossiers téléphoniques.
L'investigation technique par des analystes et techniciens autorisés.
La supervision des événements dans un environnement SOC.
Les exercices de cybersécurité et les environnements de recherche contrôlés.
Limites et sécurité
Nécessite un PBX, un SBC, un opérateur ou un flux SIP accessible.
Le relay capture les métadonnées SIP UDP, pas les conversations audio.
Les informations IP/ASN ne prouvent pas la localisation réelle de l'appelant.
Les scores sont heuristiques et doivent être validés.
La durée de sonnerie doit être mesurée ou fournie par une source fiable.
L'API HTTP et Honeyremote ne disposent pas nécessairement de protections complètes intégrées.
Ne pas exposer les interfaces d'administration sur Internet sans authentification et chiffrement.
Respecter le RGPD, les obligations télécoms et les règles de conservation des journaux.
Licence

Licence à choisir avant publication : MIT ou Apache-2.0.

HoneyPhone OSS — SIP Collection | Robocall Detection | Threat Intelligence | Remote Technician Investigation
