# Slackkanaler

Det er per nå tre alertkanaler som babylon logger til:

| Kanal                       | Mening                                                                          |
|-----------------------------|---------------------------------------------------------------------------------|
| #babylon-alerts             | Dersom et team ikke har en slackkanal kommer notifikasjonen om nedskalering hit |
| #babylon-alerts-backup      | Litt blåkopi av kanalen over, alle alerts som blir sendt får en kopi sendt hit  |
| #babylon-existential-alerts | Dersom babylon logger mye feilmeldinger blir det sendt en melding hit           |

# Alerts

Alerts blir per nå kjørt gjennom Alertmanager med Prometheusspørringer som bestemmer om og når meldinger blir sendt. Alertsene som finnes ligger i `.nais/alerts.yaml`.

| Hva        | Hvorfor                                                            | Når                          |
|------------|--------------------------------------------------------------------|------------------------------|
| Detektert  | En applikasjon har blitt markert som feilende                      | Så fort den starter å feile  |
| Rollout    | Dersom en applikasjon kan rulles tilbake sendes denne              | 24 timer etter sist varsling |
| Nedskalert | Applikasjonen kunne ikke rulles tilbake og ble satt til 0 replicas | 24 timer etter sist varsling |

Det er i tilegg et par interne alerts i samme fil:

| Hva      | Hvorfor                                    | Når                      |
|----------|--------------------------------------------|--------------------------|
| Nede     | Dersom det ikke finnes replicas av babylon | Så fort det er detektert |
| Feilrate | Dersom det logges mye feil                 | Fortløpende              |
| Backups  | Kopier av alerts sendt til teams           | Fortløpende              |

# NAIS

Vi har lagt til en ny blokk i [`nais.yaml`](https://doc.nais.io/nais-application/application/#cleanup) for å kunne konfigurere om og hva babylon vil gjøre med applikasjonen. Disse involverer hvorvidt babylon faktisk skal røre applikasjonen, strategien som babylon vil bruke (om den kan rulles tilbake og/eller skaleres ned) og hvor lang tid det tar fra babylon marker den til den faktisk blir slettet.