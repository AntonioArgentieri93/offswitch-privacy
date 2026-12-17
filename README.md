# Informativa sulla Privacy – OffSwitch

**Ultimo aggiornamento:** 17 dicembre 2026

La presente informativa descrive come l'applicazione Android **OffSwitch** ("l'App"), sviluppata da **[Antonio Argentieri]**, gestisce i dati degli utenti.

## 1. Architettura 100% locale e assenza di raccolta dati
OffSwitch è progettata secondo il principio *privacy-first* e funziona **interamente in locale** sul dispositivo dell'utente.
- Non è richiesta alcuna registrazione o creazione di account.
- Non utilizziamo server esterni, cloud proprietari o sistemi di intelligenza artificiale.
- Non raccogliamo, non trasmettiamo, non vendiamo né condividiamo dati personali o di utilizzo con terze parti.

## 2. Dati salvati sul dispositivo
I seguenti dati vengono creati e salvati esclusivamente nel database locale del telefono dell'utente (e possono essere esportati o eliminati manualmente dall'utente in qualsiasi momento tramite la funzione di backup locale o disinstallando l'App):
- Orari di lavoro e budget orario impostati.
- Elenco delle app selezionate per lo Scudo Notifiche e relative regole di filtro.
- Attività personali, rituali di chiusura e pensieri parcheggiati inseriti dall'utente.

## 3. Permessi Android utilizzati
- **Accesso alle notifiche (`NotificationListenerService`):** utilizzato esclusivamente in locale sul dispositivo, su attivazione volontaria dell'utente, per silenziare o filtrare le notifiche lavorative negli orari scelti. Il contenuto delle notifiche viene elaborato in tempo reale solo nella memoria temporanea (RAM) per applicare eventuali filtri impostati dall'utente e non viene mai salvato su disco né inviato all'esterno.
- **Allarmi e notifiche (`AlarmManager` / `POST_NOTIFICATIONS`):** utilizzati per inviare puntualmente gli avvisi di fine giornata, il riepilogo del tempo extra e il richiamo mattutino dei pensieri parcheggiati.
- **Ottimizzazione batteria:** l'App può guidare l'utente a verificare le impostazioni di risparmio energetico del dispositivo per garantire l'affidabilità degli avvisi orari.

## 4. Acquisti in-app (OffSwitch Pro)
Eventuali abbonamenti o acquisti una tantum vengono gestiti esclusivamente tramite **Google Play Billing**. Lo sviluppatore non riceve né memorizza i dati della carta di pagamento dell'utente.

## 5. Contatti
Per qualsiasi domanda o chiarimento sulla presente informativa sulla privacy, puoi contattare lo sviluppatore all'indirizzo:
**antonioarg_dev@outlook.it**

---

# Privacy Policy – OffSwitch (English)

**Last updated:** December 17, 2026

This privacy policy describes how the **OffSwitch** Android application ("the App"), developed by **Antonio Argentieri**, handles user data.

## 1. 100% Local Architecture & No Data Collection
OffSwitch is built on a *privacy-first* approach and operates **entirely locally** on the user's device.
- No account registration or login is required.
- We do not use external servers, proprietary cloud storage, or artificial intelligence systems.
- We do not collect, transmit, sell, or share personal or usage data with third parties.

## 2. Data Stored on the Device
The following data is created and stored exclusively in the local database on the user's phone (and can be manually exported or deleted by the user at any time via the local backup feature or by uninstalling the App):
- Work schedules and time budgets set by the user.
- List of apps selected for the Notification Shield and related filter rules.
- Personal activities, shutdown rituals, and parked thoughts entered by the user.

## 3. Android Permissions Used
- **Notification Access (`NotificationListenerService`):** used exclusively locally on the device, upon voluntary activation by the user, to mute or filter work-related notifications during chosen hours. Notification content is processed in real time in temporary memory (RAM) only to apply any filters set by the user and is never saved to disk or sent outside the device.
- **Alarms and Notifications (`AlarmManager` / `POST_NOTIFICATIONS`):** used to deliver timely end-of-day reminders, extra time summaries, and morning prompts for parked thoughts.
- **Battery Optimization:** the App may guide the user to check device battery optimization settings to ensure the reliability of scheduled alerts.

## 4. In-App Purchases (OffSwitch Pro)
Any subscriptions or one-time purchases are processed exclusively through **Google Play Billing**. The developer does not receive or store the user's payment card details.

## 5. Contact
For any questions or clarifications regarding this privacy policy, please contact the developer at:
**antonioarg_dev@outlook.it**
