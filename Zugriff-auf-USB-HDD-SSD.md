# Wie packe ich den gesamten Inhalt des Ordners "/home/valheim" als ZIP in den Ordner "/mnt/usb_hdd/valheim.zip"?

Um den gesamten Inhalt des Ordners /home/valheim als ZIP-Datei zu packen und diese Datei im Ordner /mnt/usb_hdd/valheim.zip zu speichern, können Sie den Befehl zip verwenden. Falls zip noch nicht installiert ist, installieren Sie es zuerst:

```Bash
sudo apt update && sudo apt install zip
```

Schritte:
	1.	Packen Sie den Ordnerinhalt in eine ZIP-Datei:

```Bash
zip -r /mnt/usb_hdd/valheim.zip /home/valheim/*
```

Erklärung:
	•	zip: Startet das Packprogramm.
	•	-r: Rekursive Option, um alle Unterverzeichnisse und Dateien einzuschließen.
	•	/mnt/usb_hdd/valheim.zip: Zielpfad und Name der ZIP-Datei.
	•	/home/valheim/*: Packt nur den Inhalt des Ordners, nicht den Ordner selbst.

	2.	Packen Sie den gesamten Ordner (inkl. des Ordners selbst):
Falls Sie den gesamten Ordner (inklusive des Ordnernamens) packen möchten:

```Bash
zip -r /mnt/usb_hdd/valheim.zip /home/valheim
```

Hier wird der Ordner valheim als Wurzelordner in der ZIP-Datei enthalten sein.

----

Wichtige Hinweise:
	•	Stellen Sie sicher, dass Sie Schreibrechte auf /mnt/usb_hdd/ haben. Verwenden Sie sudo, falls nötig.
	•	Falls die ZIP-Datei bereits existiert, wird sie überschrieben.
	•	Für große Dateien und Verzeichnisse könnten Sie stattdessen tar.gz verwenden, da es schneller und platzsparender ist:

```Bash
tar -czvf /mnt/usb_hdd/valheim.tar.gz /home/valheim
```