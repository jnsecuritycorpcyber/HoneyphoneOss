HoneyPhone OSS

Honeypot téléphonique en Python modulaire composé de trois fichiers reliés : honeyphone.py (scripts de démarchage/fraude codés en dur et matching), honeyphone_server.py (moteur SQLite, enrichissement MaxMind optionnel, empreintes conn_hash, API /ingest et /dossier, listener SIP UDP optionnel) et sip_intercept_relay.py (capture UDP SIP INVITE et rejeu/envoi de payloads vers /ingest).

Note : un numéro affiché (comme +33) peut être spoofé. L'analyse phonenumbers, la résolution IP/ASN et les empreintes fournissent des indices de corrélation, pas une preuve d'identité ni de localisation physique exacte.

Architecture des fichiers
- honeyphone.py : contient DEFAULT_SCRIPTS, normalize_text(), script_similarity() et match_scripts().
- honeyphone_server.py : contient MaxMindEnricher, HoneyPhoneEngine, start_sip_udp_listener(), le serveur HTTP (POST /ingest, GET /dossier/<numero_e164>) et la persistance SQLite.
- sip_intercept_relay.py : script dédié à la capture UDP SIP (--mode capture, extraction des en-têtes et de l'IP SDP c=IN IP4, export JSONL) et au rejeu (--mode replay) vers POST /ingest.

Fonctionnalités
- Détection de scripts : correspondance floue sur DEFAULT_SCRIPTS (ou ta propre liste) avec ajout du flag SCRIPT_MATCH et conservation des correspondances dans le dossier.
- Ingestion réelle : serveur HTTP local (POST /ingest) et consultation de dossier (GET /dossier/<numero_e164>).
- Persistance SQLite : table calls avec index sur conn_hash et caller_e164.
- Analyse téléphonique : extraction des URI SIP (sip:, sips:, tel:), format E.164, indicatif pays, type de ligne, région et opérateur estimés via phonenumbers.
- Indices réseau & spoofing : ping calls (sonnerie inférieure ou égale à 2,5 s), écart pays IP / +33, séparation IP SIP / IP RTP, écart P-Asserted-Identity, attestation STIR/SHAKEN faible ou absente, recoupement de numéros partageant le même conn_hash et motifs d'appels répétés.
- Extraction d'artefacts : e-mails, URLs et numéros alternatifs présents dans le transcript, le DTMF/callback, Contact ou PAI.
- Capture socket dédiée : collecte des trames INVITE en JSONL et transfert optionnel vers /ingest.

Prérequis
- Python 3.10+
- phonenumbers
- Optionnel : geoip2 + bases locales MaxMind (GeoLite2-Country.mmdb, GeoLite2-ASN.mmdb)

Installation
git clone <url-du-repo>
cd honeyphone-oss
python -m venv .venv
source .venv/bin/activate
pip install phonenumbers geoip2

(Sur Windows : .venv\Scripts\activate)

Lancement
Terminal 1 - Moteur et API (avec listener SIP UDP optionnel) :
export GEOIP_COUNTRY_DB=/chemin/GeoLite2-Country.mmdb
export GEOIP_ASN_DB=/chemin/GeoLite2-ASN.mmdb
SIP_UDP_PORT=5060 python honeyphone_server.py

Terminal 2 - Capture UDP dédiée et transfert vers /ingest :
python sip_intercept_relay.py --mode capture --watched-number +33939000000 --bind-port 5061 --ingest-url [http://127.0.0.1:8787/ingest](http://127.0.0.1:8787/ingest)

Rejeu d'un fichier JSONL capturé :
python sip_intercept_relay.py --mode replay --watched-number +33939000000 --input-jsonl captured_payloads.jsonl --ingest-url [http://127.0.0.1:8787/ingest](http://127.0.0.1:8787/ingest)

Consultation d'un dossier :
curl "[http://127.0.0.1:8787/dossier/%2B33612345678](http://127.0.0.1:8787/dossier/%2B33612345678)"

Limites & sécurité
- Nécessite un PBX/SBC, un opérateur ou un flux SIP réel pour alimenter /ingest ou le socket UDP.
- Pas d'authentification ni de TLS intégrés : garder sur 127.0.0.1 ou placer derrière un reverse proxy authentifié.
- Le listener socket n'extrait que les en-têtes/IP observables ; il ne peut pas révéler l'identité cachée derrière un spoofing.
- Vérifier les obligations légales (RGPD, télécoms, rétention des logs) avant mise en service.

Licence
À choisir avant publication : MIT ou Apache-2.0.
