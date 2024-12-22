# Ich habe noch ein Steamspiel, was aktuell herunterlädt. Wie kann ich Windows ohne Nachfrage durch einen Befehl nach 59min automatisch runterfahren lassen?

Um deinen PC ohne Nachfrage nach 59 Minuten automatisch herunterzufahren, kannst du die **Eingabeaufforderung** oder **PowerShell** verwenden. Hier ist der Befehl:

1. Öffne die **Eingabeaufforderung** (CMD) oder **PowerShell** als normaler Benutzer.
2. Gib den folgenden Befehl ein:

   ```cmd
   shutdown -s -t 3540
   ```

   ### Erklärung:
   - `-s`: Shutdown-Befehl (Herunterfahren).
   - `-t`: Zeit in Sekunden, bis das Herunterfahren erfolgt.
   - `3540`: 59 Minuten entsprechen 3540 Sekunden.

3. Drücke **Enter**, um den Befehl auszuführen.

---

### Herunterfahren abbrechen
Falls du den Shutdown später stornieren möchtest, kannst du folgenden Befehl verwenden:

```cmd
shutdown -a
```

**-a** steht für "Abort" und hebt das geplante Herunterfahren auf.

---

Damit wird dein PC automatisch nach 59 Minuten heruntergefahren, ohne weitere Bestätigung.