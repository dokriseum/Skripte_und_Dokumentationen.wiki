# Wie füge ich auf meinem Discordserver den Bot hinzu?

Um deinen Bot mit der **Client-ID `1306368049338777660`** und dem Berechtigungslevel `8` auf deinen Server einzuladen, folge diesen Schritten:

---

### 1. **OAuth2-Link erstellen**
Verwende diesen Link, indem du deine **Client-ID** einfügst:

```
https://discord.com/oauth2/authorize?client_id=1306368049338777660&permissions=8&scope=bot
```

- **Parameter-Erklärung:**
  - `client_id=1306368049338777660`: Deine Bot-Client-ID.
  - `permissions=8`: Administratorrechte (Berechtigungslevel `8` gibt dem Bot vollen Zugriff).
  - `scope=bot`: Der Bot wird als klassischer Bot hinzugefügt.

---

### 2. **Bot auf deinen Server einladen**
1. Kopiere den oben generierten Link und öffne ihn in deinem Browser.
2. Wähle in der Liste den Server aus, auf dem du den Bot hinzufügen möchtest.
   - **Hinweis:** Du benötigst Administratorrechte auf dem Server.
3. Bestätige die Berechtigungen und klicke auf **Autorisieren**.
4. Verifiziere dich gegebenenfalls über das CAPTCHA.

---

### 3. **Bot starten**
Stelle sicher, dass dein Bot-Token korrekt in deinem Bot-Code hinterlegt ist, und starte das Programm, das deinen Bot ausführt.

---

Wenn du Fragen hast oder etwas nicht funktioniert, melde dich gerne! 😊

***


***


***

# Was kann man sonst als Berechtigungslevel angeben?

<html><head></head><body><p>Bei Discord-Bots kannst du das Berechtigungslevel über den Parameter <code>permissions</code> in der URL anpassen. Es gibt eine Vielzahl von Berechtigungen, die du deinem Bot geben kannst. Jede Berechtigung hat einen spezifischen Wert, und du kannst sie kombinieren, indem du die entsprechenden Werte summierst.</p>
<hr>
<h3><strong>Übersicht der Berechtigungen</strong></h3>

Berechtigung | Beschreibung | Wert
-- | -- | --
CREATE_INSTANT_INVITE | Erstellen von Einladungslinks | 1
KICK_MEMBERS | Mitglieder vom Server kicken | 2
BAN_MEMBERS | Mitglieder vom Server bannen | 4
ADMINISTRATOR | Alle Berechtigungen ohne Einschränkungen | 8
MANAGE_CHANNELS | Kanäle erstellen/bearbeiten/löschen | 16
MANAGE_GUILD | Servereinstellungen bearbeiten | 32
ADD_REACTIONS | Reaktionen hinzufügen | 64
VIEW_AUDIT_LOG | Audit-Log einsehen | 128
PRIORITY_SPEAKER | Priorität in Sprachkanälen | 256
STREAM | Livestreaming in Sprachkanälen | 512
VIEW_CHANNEL | Kanäle ansehen | 1024
SEND_MESSAGES | Nachrichten senden | 2048
SEND_TTS_MESSAGES | Text-to-Speech-Nachrichten senden | 4096
MANAGE_MESSAGES | Nachrichten löschen/pinnen | 8192
EMBED_LINKS | Links einbetten | 16384
ATTACH_FILES | Dateien anhängen | 32768
READ_MESSAGE_HISTORY | Nachrichtenverlauf lesen | 65536
MENTION_EVERYONE | Alle und @here erwähnen | 131072
USE_EXTERNAL_EMOJIS | Externe Emojis benutzen | 262144
VIEW_GUILD_INSIGHTS | Serveranalysen einsehen | 524288
CONNECT | Sprachkanäle betreten | 1048576
SPEAK | In Sprachkanälen sprechen | 2097152
MUTE_MEMBERS | Mitglieder stummschalten | 4194304
DEAFEN_MEMBERS | Mitglieder taub schalten | 8388608
MOVE_MEMBERS | Mitglieder in andere Sprachkanäle verschieben | 16777216
USE_VAD | Sprachaktivierungsfunktion nutzen | 33554432
CHANGE_NICKNAME | Eigene Nicknames ändern | 67108864
MANAGE_NICKNAMES | Nicknames anderer ändern | 134217728
MANAGE_ROLES | Rollen erstellen/löschen/bearbeiten | 268435456
MANAGE_WEBHOOKS | Webhooks erstellen/löschen/bearbeiten | 536870912
MANAGE_EMOJIS_AND_STICKERS | Emojis und Sticker erstellen/löschen/bearbeiten | 1073741824
USE_APPLICATION_COMMANDS | Slash-Commands nutzen | 2147483648
REQUEST_TO_SPEAK | In Bühne sprechen anfordern | 4294967296
MANAGE_EVENTS | Ereignisse erstellen/bearbeiten/löschen | 8589934592
MANAGE_THREADS | Threads erstellen/löschen/verwalten | 17179869184
CREATE_PUBLIC_THREADS | Öffentliche Threads erstellen | 34359738368
CREATE_PRIVATE_THREADS | Private Threads erstellen | 68719476736
USE_EXTERNAL_STICKERS | Externe Sticker nutzen | 137438953472
SEND_MESSAGES_IN_THREADS | Nachrichten in Threads senden | 274877906944
START_EMBEDDED_ACTIVITIES | Eingebettete Aktivitäten starten | 549755813888
MODERATE_MEMBERS | Mitglieder zeitweise stummschalten | 1099511627776


<hr>
<h3><strong>Beispiel: Spezifische Berechtigungen auswählen</strong></h3>
<p>Du möchtest dem Bot nur die Berechtigungen geben, Nachrichten zu senden, Nachrichten zu löschen und Reaktionen hinzuzufügen:</p>
<ul>
<li><code>SEND_MESSAGES (2048) + MANAGE_MESSAGES (8192) + ADD_REACTIONS (64) = 10304</code></li>
</ul>
<p>URL:</p>
<pre><code>https://discord.com/oauth2/authorize?client_id=1306368049338777660&amp;permissions=10304&amp;scope=bot
</code></pre>
<hr>
<h3><strong>Empfehlung</strong></h3>
<ul>
<li>Für vollständige Kontrolle wähle <code>permissions=8</code>.</li>
<li>Für eingeschränkte Berechtigungen kombiniere Werte nach Bedarf.</li>
</ul>
<p>Hast du eine spezifische Konfiguration im Sinn? Ich helfe gerne! 😊</p></body></html>

***

***

***

***

***

# Rechne mir alles zusammen.

Die Summe aller Berechtigungen ergibt einen Wert von **2.199.023.255.551**. Dies wäre der höchste Berechtigungswert, den du deinem Bot geben kannst. 

Falls du eine bestimmte Kombination benötigst, lass es mich wissen, und ich helfe dir, die entsprechende Berechtigung zu berechnen! 😊

***

***

***

# Ich hätte gerne einmal alle diese aufgeführten Berechtigungen. <BILD>

Die gezeigten Berechtigungen auf deinem Screenshot gehören zu den OAuth2-Scopes, die definieren, welche Aktionen oder Daten dein Bot oder deine Anwendung auf Discord ausführen bzw. einsehen darf.

Ich liste hier die aufgeführten OAuth2-Scopes und deren Bedeutung:

---

### **Alle aufgeführten Scopes**

1. **identify**  
   - Zugriff auf grundlegende Benutzerinformationen wie Benutzer-ID, Benutzername und Avatar.

2. **email**  
   - Zugriff auf die registrierte E-Mail-Adresse des Nutzers.

3. **guilds**  
   - Zugriff auf die Liste der Server, denen der Nutzer angehört.

4. **guilds.join**  
   - Den Bot dem Server des Nutzers automatisch beitreten lassen.

5. **guilds.channels.read**  
   - Zugriff auf die Kanäle eines Servers (nur Metadaten, keine Inhalte).

6. **guilds.members.read**  
   - Zugriff auf Mitgliederinformationen eines Servers.

7. **gdm.join**  
   - Gruppen-Direktnachrichten beitreten.

8. **rpc**  
   - Zugriff auf die RPC-Schnittstelle (Remote Procedure Call).

9. **rpc.voice.read**  
   - Zugriff auf Sprachstatus über RPC.

10. **rpc.voice.write**  
   - Sprachstatus über RPC ändern.

11. **rpc.notifications.read**  
   - Zugriff auf Benachrichtigungen über RPC.

12. **rpc.activities.write**  
   - Aktivitäten über RPC aktualisieren.

13. **rpc.screenshare.read**  
   - Zugriff auf Screensharing-Status.

14. **rpc.screenshare.write**  
   - Screensharing über RPC kontrollieren.

15. **rpc.video.read**  
   - Zugriff auf Video-Status über RPC.

16. **rpc.video.write**  
   - Video-Status über RPC aktualisieren.

17. **webhook.incoming**  
   - Webhooks erstellen.

18. **applications.builds.read**  
   - Zugriff auf Builds der Anwendung.

19. **applications.builds.upload**  
   - Builds hochladen.

20. **applications.entitlements**  
   - Zugriff auf Entitlements der Anwendung.

21. **applications.commands**  
   - Slash-Commands registrieren und verwalten.

22. **applications.commands.permissions.update**  
   - Berechtigungen von Slash-Commands verwalten.

23. **applications.store.update**  
   - Zugriff auf die Store-Informationen der Anwendung.

24. **activities.read**  
   - Aktivitäten des Nutzers einsehen.

25. **activities.write**  
   - Aktivitäten des Nutzers aktualisieren.

26. **connections**  
   - Zugriff auf verbundene Konten des Nutzers (z. B. Twitch, YouTube).

27. **messages.read**  
   - Zugriff auf Direktnachrichten des Nutzers.

28. **role_connections.write**  
   - Rollen an Nutzer basierend auf verknüpften Konten vergeben.

29. **voice**  
   - Sprachaktivität verwalten.

30. **relationships.read**  
   - Zugriff auf Freundesliste des Nutzers.

31. **relationships.write**  
   - Freundschaften verwalten.

32. **dm_channels.read**  
   - Zugriff auf Direktnachrichtenkanäle.

33. **dm_channels.messages.write**  
   - Direktnachrichten senden.

34. **dm_channels.messages.read**  
   - Direktnachrichten lesen.

35. **presences.read**  
   - Online-/Offline-Status des Nutzers einsehen.

36. **presences.write**  
   - Status des Nutzers verwalten.

37. **gateway.connect**  
   - Zugriff auf den Gateway (Echtzeit-API) für direkte Events.

38. **openid**  
   - OpenID-Zugriff, um Authentifizierung für externe Dienste zu ermöglichen.

39. **sdk.social_layer**  
   - Zugriff auf Social-Layer-APIs.

40. **payment_sources.country_code**  
   - Zahlungsland des Nutzers einsehen.

41. **account.global_name.update**  
   - Den globalen Namen des Nutzers ändern.

---

### **OAuth2-URL für alle Scopes**

Falls du alle diese Scopes in der OAuth2-URL verwenden möchtest, generiere die URL so:

```
https://discord.com/oauth2/authorize?client_id=DEINE_CLIENT_ID&scope=identify+email+guilds+guilds.join+guilds.channels.read+guilds.members.read+gdm.join+rpc+rpc.voice.read+rpc.voice.write+rpc.notifications.read+rpc.activities.write+rpc.screenshare.read+rpc.screenshare.write+rpc.video.read+rpc.video.write+webhook.incoming+applications.builds.read+applications.builds.upload+applications.entitlements+applications.commands+applications.commands.permissions.update+applications.store.update+activities.read+activities.write+connections+messages.read+role_connections.write+voice+relationships.read+relationships.write+dm_channels.read+dm_channels.messages.write+dm_channels.messages.read+presences.read+presences.write+gateway.connect+openid+sdk.social_layer+payment_sources.country_code+account.global_name.update
```

Ersetze `DEINE_CLIENT_ID` durch die ID deines Bots.

---

### **Hinweis**
Nicht alle Scopes sind für jeden Bot oder jede Anwendung notwendig. Wähle nur die Scopes aus, die du benötigst, um Sicherheitsrisiken zu minimieren. Wenn du Hilfe bei der Auswahl benötigst, lass es mich wissen! 😊