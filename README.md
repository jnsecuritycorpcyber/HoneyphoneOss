HoneyPhone OSS

Honeypot téléphonique en Python pour ingérer des appels entrants via un connecteur SIP/PBX ou webhook, repérer les ping calls et scripts connus, croiser l'indicatif avec l'IP/ASN (bases locales MaxMind optionnelles), regrouper les indices par empreinte de connexion et exporter logs + graphe JSON.

Note : un numéro affiché (comme +33) peut être spoofé. L'analyse phonenumbers, la résolution IP/ASN et les empreintes fournissent des indices de corrélation, pas une preuve d'identité ni de localisation physique exacte.

Fonctionnalités
- Ingestion réelle : serveur HTTP local (POST /ingest) et consultation de dossier (GET /dossier/<numero_e164>).
- Persistance SQLite : historique des appels, index sur conn_hash et caller_e164.
- Analyse téléphonique : format E.164, indicatif pays, type de ligne, région et opérateur estimés via phonenumbers.
- Indices réseau & spoofing : détection des ping calls (sonnerie inférieure ou égale à 2,5 s), écart pays IP vs indicatif +33, séparation IP SIP / IP RTP, écart P-Asserted-Identity, attestation STIR/SHAKEN faible ou absente.
- Empreintes & corrélation : hash de connexion (conn_hash), habitudes horaires, recoupement de numéros partageant la même empreinte, extraction d'e-mails/URLs/numéros alternatifs présents dans le transcript, DTMF ou en-têtes.
- Score & export : score de risque de 0 à 100 et export de graphe (nodes / edges).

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
export GEOIP_COUNTRY_DB=/chemin/GeoLite2-Country.mmdb
export GEOIP_ASN_DB=/chemin/GeoLite2-ASN.mmdb
python honeyphone_real.py

Le script demande le numéro E.164 à surveiller et démarre l'écoute sur 127.0.0.1:8787.

Limites & sécurité
- Nécessite un PBX/SBC/opérateur ou script externe pour pousser les événements réels vers /ingest.
- Pas d'authentification ni de TLS intégrés : garder sur 127.0.0.1 ou placer derrière un reverse proxy authentifié.
- L'extraction d'e-mails/URLs ne fonctionne que sur ce qui est explicitement exposé dans le flux.
- Vérifier les obligations légales (RGPD, télécoms, rétention des logs) avant mise en service.

Licence
À choisir avant publication : MIT ou Apache-2.0.
