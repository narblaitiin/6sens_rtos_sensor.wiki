# Contexte

Les glissements de terrain et éboulements représentent un risque naturel dont les dommages potentiels peuvent être importants (décès, destruction d'infrastructures). 
C'est pourquoi, le CITI et le CEREMA développent des capteurs de vibration pour suivre les chutes de pierres/blocs dans les sites à risque. L'objectif est de pouvoir anticiper ces risques, et donc s'y préparer [1].

Ces capteurs seront déployés en réseau pour informer les géologues des événements sismiques annonciateurs d'une chute de bloc. L'objectif est que chaque capteur mesure en continu la vibration du sol, et informe via un message LoRaWAN lorsqu'un événement sismique est détecté.



[1] Faillettaz, J., Funk, M., Beutel, J., & Vieli, A. (2019). Towards early warning of gravitational slope failure with co-detection of microseismic activity: the case of an active rock glacier. Natural Hazards and Earth System Sciences, 19(7), 1399-1413.

## Format des messages

Le capteur envoie plusieurs types de messages :
- Message de statut (BTH_payload_t): 

Le header `src/data_types.h` définit le format des messages envoyés par le capteurs. Les messages sont décodés par la gateway et transmis au format JSON au backend (Base de donnée + Visualisation Grafana).

Le format d'une anomalie est le suivant:
```json
{
      "ID": 2,
      "MaxSTA": 2664,
      "MeanSTA": 1510,
      "MinSTA": 55,
      "STALTA": 3.56,
      "Timestamp": 1790066982498
}
```