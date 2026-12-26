HoneyPhone OSS

Honeypot téléphonique en Python pour analyser des appels entrants, repérer les ping calls et les scripts de démarchage/fraude connus, croiser l'indicatif du numéro avec le pays de l'IP SIP (si fourni) et exporter un graphe d'appels en JSON.

Note : un numéro affiché (comme +33) peut être spoofé. L'estimation via phonenumbers et la comparaison avec ip_country donnent un indice de corrélation, pas une preuve de localisation physique.

Fonctionnalités
- Normalisation de texte et détection de scripts sur DEFAULT_SCRIPTS (ou ta propre liste)
- Détection des ping calls (sonnerie inférieure ou égale à 2,5 s)
- Analyse du numéro : format E.164, indicatif pays, région et opérateur estimés via phonenumbers
- Alerte d'incohérence SIP/IP si un appel +33 arrive avec un ip_country différent de FR
- Score de risque de 0 à 100 et export d'un graphe (nodes / edges) dans honeyphone_oss_graph.json

Prérequis
- Python 3.10+
- phonenumbers

Installation
git clone <url-du-repo>
cd honeyphone-oss
python -m venv .venv
source .venv/bin/activate
pip install phonenumbers

(Sur Windows : .venv\Scripts\activate)

Lancement rapide
python honeyphone_oss.py

Le script demande le numéro à surveiller (ou utilise +33939000000 par défaut), ingère deux appels d'exemple et génère honeyphone_oss_graph.json.

Utilisation en Python
from honeyphone_oss import HoneyPhoneOSS, IncomingCall

hp = HoneyPhoneOSS(honeypot_number="+33939000000")
hp.ingest_call(
    IncomingCall(
        honeypot_number="+33939000000",
        caller_number="+33186650000",
        ring_duration_s=1.1,
        transcript="",
        sip_ip="185.220.101.4",
        ip_country="DE",
    )
)
graph = hp.build_graph()
hp.export_graph("graph.json")

Format de sortie
- product et version (0.1.0-oss)
- nodes : le numéro honeypot et les appelants (région et opérateur estimés)
- edges : liens source -> cible avec le nombre d'appels, de ping calls, le score max et les flags

Limites
- Pas de base de données ni d'API incluse
- Le pays de l'IP doit être passé en entrée (pas de lookup GeoIP intégré)
- Pas d'anonymisation des numéros par défaut

Licence
MIT ou Apache-2.0 (à choisir avant publication)
