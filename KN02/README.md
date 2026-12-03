## A
![LearnerLab_started](/img/Screenshot_1_started.png)
![EC2](img/Screenshot_2_EC2.png)


## B1
Das sind die details der Instanz
![OS](img/Screenshot_3_B1_ubuntu_ausgewählt.png)

Bestätigung dass die Instanz iniitiert wurde
![instanz_iniitiert](/img/Screenshot_4_B1_instance_initiiert.png)


## B2

Die Daten der Instanz:
![details_fastfetch](img/Screenshot_9_fastfetch.png)

Der Beweis dass nur einer der zwei SSH keys zugriff hat:
![SSH_key_check](img/Screenshot_5_B2_SSH.png)

Die Ausgabe vom public_key auf dem lokalen Gerät:
![SSH_public](/img/Screenshot_6.5_public_key.png)
Die Ausgabe vom public_key ain dem authorized_keys file auf der Instanz
![authorized_keys](/img/Screenshot_6.5_public_key.png)

Der ssh public key ist in authorized_keys weil das der SSH-key ist der welcher Zugriff auf das gerät hat. Und dadurch kontrolliert werden kann welche Geräte auf die Instanz zugreiffen darf. 


## C1
![details_instance](/img/Screenshot_fuenfterTryDetails.png)
![details_instance_with_ip](/img/Screenshot_fuenfterTrydetailsMitIP.png)

![ubuntuaccess](/img/Screenshot_fuenfterTryUbuntu.png)
![userAccess](/img/Screenshot_fuenfterTryUser.png)
![accessDenied](/img/Screenshot_fuenfterTry_access_denied.png)


## C2
Beweis dass die packages aus dem yaml installiert wurden:
![htop](/img/Screenshot_13_package_installed.png)

Output-log des cloud-init
![outputlog](/img/Screenshot_14_output_log.png)

### reflexion C3
Da ich dieselbe cloud-init-Datei sowohl lokal mit Multipass als auch in AWS verwenden konnte, ist meine Konfiguration portabel: Sie ist nicht an einen bestimmten Anbieter gebunden, sondern beschreibt nur, wie der Server am Ende aussehen soll. Egal wo die Instanz gestartet wird, bekommt sie dieselben Benutzer, SSH-Keys, Pakete und Einstellungen. Ausserdem ist die Konfiguration als Textdatei gespeichert, kann versioniert werden (z.B. mit Git) und liefert jedes Mal das gleiche, nachvollziehbare Ergebnis. Bei GUI-Klicks ist das prinzipiell unmöglich, weil die Klicks nirgends als wiederverwendbare Datei festgehalten werden und jede Oberfläche (AWS-Konsole, Multipass, andere Anbieter) anders aufgebaut ist. Man muss also alles von Hand wiederholen, was fehleranfällig ist und nie garantiert genau gleich ausfällt.