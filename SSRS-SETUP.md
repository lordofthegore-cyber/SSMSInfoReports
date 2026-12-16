# SSRS-Bereitstellung mit CMS-Serverauswahl

## Aufbau

Alle 18 RDL-Dateien sind für die Ausführung im SSRS-Webportal angepasst:

- Die gemeinsame Datenquelle `CMS` verbindet sich mit dem Central Management Server.
- Das Dataset `CMSRegisteredServers` liest die CMS-Registrierungen und Gruppen aus dessen `msdb`.
- Der sichtbare Pflichtparameter `ServerName` zeigt ein Dropdown mit der Beschriftung `SQL Server (CMS)`.
- Der Parameterwert ist die tatsächliche Serveradresse, nicht der Registrierungsname oder ein Linked-Server-Alias.
- Die eingebettete Datenquelle `master` verbindet sich direkt mit dem ausgewählten SQL Server und verwendet Windows-Authentifizierung.
- Alle Drillthrough-Verlinkungen geben `ServerName` an den Zielreport weiter. Bestehende Datenbank-, Objekt- und Filterparameter bleiben erhalten.

In den RDL-Dateien werden keine Kennwörter gespeichert; bei der Übergangslösung aus Abschnitt 3a liegen sie verschlüsselt auf dem Report Server. Die bisherigen SQL-Abfragen und Reportlayouts bleiben unverändert. Die fünf ausgeblendeten, optionalen Parameter `stmt`, `params`, `Cluster`, `NonCluster` und `UniqueCnst` des Index-Reports erhalten explizite NULL-Standardwerte (`=Nothing`), damit SSRS keine vom Benutzer nicht eingebbaren Werte anfordert. Diese Version ist für SSRS vorgesehen, nicht mehr für den unveränderten Aufruf als SSMS Custom Report. Eine Kopie der ursprünglichen RDLs wurde außerhalb des Projektordners in den Sitzungsartefakten unter `files\original-reports` gesichert.

## 1. Gemeinsame CMS-Datenquelle anlegen

Im SSRS-Webportal im selben Ordner wie die Reports eine **gemeinsame Datenquelle** mit dem exakten Namen `CMS` anlegen:

- Typ: **Microsoft SQL Server**.
- Verbindungszeichenfolge: `Data Source=<CMS-Server\Instanz>;Initial Catalog=msdb`.
- `<CMS-Server\Instanz>` durch die tatsächliche Adresse des CMS ersetzen; die spitzen Klammern gehören nicht zur Adresse.
- Anmeldeinformationen: **Windows-Authentifizierung / aktueller Benutzer**, sofern Kerberos-Delegation eingerichtet ist. Die Bezeichnung hängt von der SSRS-Version ab. Ohne Delegation die gespeicherten Windows-Anmeldeinformationen aus Abschnitt 3a verwenden.

Die Reports referenzieren `CMS` relativ zu ihrem Bereitstellungsordner. Liegt die Datenquelle in einem anderen Ordner, ihre Zuordnung bei jedem Report im Portal entsprechend ändern.

CMS-Registrierungen sind etwas anderes als lokale SSMS-Registrierungen und Linked Server. Eine Stored Procedure, die ausschließlich Linked Server anlegt, füllt die CMS-Liste nicht automatisch.

## 2. CMS-Lesezugriff prüfen

Diese Abfrage auf dem CMS unter der vorgesehenen AD-Identität ausführen:

```sql
SELECT
    s.server_name AS ServerAddress,
    MIN(COALESCE(g.name + N' / ', N'') + s.name) AS DisplayName
FROM msdb.dbo.sysmanagement_shared_registered_servers_internal AS s
LEFT JOIN msdb.dbo.sysmanagement_shared_server_groups_internal AS g
    ON g.server_group_id = s.server_group_id
WHERE NULLIF(LTRIM(RTRIM(s.server_name)), N'') IS NOT NULL
    AND CHARINDEX(N';', s.server_name) = 0
    AND CHARINDEX(N'"', s.server_name) = 0
GROUP BY s.server_name
ORDER BY DisplayName, ServerAddress;
```

Mehrfachregistrierungen derselben Adresse werden zusammengefasst; als Beschriftung wird die alphabetisch erste Kombination aus Gruppe und Registrierungsname verwendet. Die Gruppe ist die direkte übergeordnete Gruppe, kein vollständiger Ordnerpfad. Leere Adressen sowie Adressen mit Semikolon oder doppeltem Anführungszeichen werden ausgeschlossen, damit sie keine zusätzlichen Connection-String-Einstellungen einschleusen können.

Die CMS-Systemtabellen sind interne Objekte: nur lesen und niemals direkt verändern. Der DBA muss die für diese Abfrage erforderlichen Leserechte prüfen und minimal vergeben. Bei Bedarf kann er die Abfrage durch eine kontrollierte Stored Procedure in einer Verwaltungsdatenbank kapseln; dann müssen die CMS-Datasets in allen Reports entsprechend angepasst werden.

Die Dropdownliste enthält alle durch diese Abfrage gelieferten Server. CMS-Gruppen sind keine Report-Zugriffssteuerung. Nur vertrauenswürdige Administratoren sollten Registrierungen verändern dürfen. Die Auswahl eines Servers gewährt keine SQL-Berechtigungen.

## 3. AD-SSO und Delegation konfigurieren

Die Anmeldung am SSRS-Portal und die Anmeldung an SQL Server sind getrennte Schritte. Für die Weitergabe der Benutzeridentität über SSRS an einen entfernten SQL Server muss die Infrastruktur entsprechend eingerichtet sein:

- Windows-Authentifizierung für das SSRS-Portal.
- Korrekte HTTP- und MSSQLSvc-SPNs für die tatsächlich verwendeten Dienstkonten, Adressen und Ports.
- Kerberos-Delegation nach den Vorgaben des AD-Administrators zum CMS **und zu jedem freigegebenen Zielserver**.
- Leseberechtigungen in der CMS-`msdb` sowie die für die Monitoring-Abfragen erforderlichen Rechte auf den Zielservern.

Neue CMS-Registrierungen erweitern nicht automatisch die Delegationsfreigaben oder SQL-Berechtigungen. Fehler wie `NT AUTHORITY\ANONYMOUS LOGON` weisen häufig auf eine fehlende oder fehlerhafte Delegation hin. Linked-Server-Login-Mappings werden nicht verwendet, da SSRS direkt zum Zielserver verbindet.

Bei jedem bereitgestellten Report die Datenquelle `master` als **eingebettete, ausdrucksbasierte Datenquelle** belassen. Sie darf nicht wieder auf eine gemeinsame statische Datenquelle namens `master` umgestellt werden, sonst geht die Serverumschaltung verloren. Die Anmeldeart richtet sich nach Abschnitt 3a.

## 3a. Hinweis: Double-Hop-Problem und Übergangslösung

### Was ist das Double-Hop-Problem?

Mit **Windows-integrierter Sicherheit** muss die AD-Identität zweimal weitergereicht werden:

```text
Browser ──(1. Hop)──> SSRS-Server ──(2. Hop)──> CMS bzw. ausgewählter SQL Server
```

Ohne eingerichtete Kerberos-Delegation darf SSRS die Benutzeridentität nicht an einen weiteren Rechner weitergeben. Der erste Hop (Anmeldung am Portal) funktioniert, der zweite Hop schlägt fehl – typischerweise mit `Login failed for user 'NT AUTHORITY\ANONYMOUS LOGON'`. Liegen SSRS und SQL Server auf demselben Rechner, tritt das Problem nicht auf. Hier verbinden sich die Reports aber mit dem CMS und vielen entfernten Servern, deshalb betrifft es **sowohl die Datenquelle `CMS` als auch die eingebettete Datenquelle `master`**.

Die saubere Lösung ist Kerberos-Constrained-Delegation (Abschnitt 3). Solange sie nicht eingerichtet ist, kann die folgende Übergangslösung genutzt werden.

### Aktuelle Übergangslösung: Gespeicherte Windows-Anmeldeinformationen

Statt die Identität des Browserbenutzers weiterzugeben, speichert SSRS ein Windows-Konto und meldet sich damit selbst am Zielserver an. Dadurch entfällt die Delegation: SSRS ist der erste Hop zum SQL Server.

1. **Gemeinsame Datenquelle `CMS`** im Webportal öffnen:
   - **Using the following credentials / Mithilfe der folgenden Anmeldeinformationen** wählen.
   - Anmeldeinformationstyp **Windows-Benutzername und Kennwort** bzw. Benutzername und Kennwort mit der Option **Als Windows-Anmeldeinformationen verwenden** (Bezeichnung je nach SSRS-Version).
   - Konto im Format `DOMÄNE\Konto` und Kennwort eintragen.
   - **Verbindung testen** und speichern.
2. **Bei jedem der 18 Reports** unter **Verwalten → Datenquellen** die eingebettete Datenquelle `master` öffnen:
   - Die ausdrucksbasierte Verbindungszeichenfolge unverändert lassen.
   - Dieselbe Anmeldeart und dasselbe Konto wie bei `CMS` hinterlegen und speichern.
   - Ob **Verbindung testen** bei der ausdrucksbasierten Verbindung funktioniert, hängt von der SSRS-Version ab; maßgeblich ist das Ausführen des Reports.
3. **Ohne Option „Identität des authentifizierten Benutzers annehmen / Impersonate the authenticated user“** arbeiten. Diese Option setzt bei SQL Server `EXECUTE AS`-Rechte voraus und ist für diesen Zweck nicht nötig.

Das gespeicherte Windows-Konto benötigt auf dem **SSRS-Server** das Benutzerrecht **Lokal anmelden zulassen / Allow log on locally** (Lokale Sicherheitsrichtlinie → Zuweisen von Benutzerrechten), ohne gleichzeitige Verweigerung. Andernfalls schlägt die Anmeldung trotz korrektem Kennwort fehl.

Die Einstellungen werden pro Report auf dem Server gespeichert. Nach jedem erneuten Hochladen oder Neuanlegen eines Reports die Anmeldeinformationen der Datenquelle `master` kontrollieren und bei Bedarf neu setzen. Bei 18 Reports kann das Setzen der Anmeldeinformationen per SSRS-Web-Service bzw. PowerShell-Modul `ReportingServicesTools` automatisiert werden.

### Konsequenzen der Übergangslösung

- **Alle Benutzer sehen die Daten mit den Rechten des gespeicherten Kontos.** Die AD-Identität des Browserbenutzers wird für den SQL-Zugriff nicht mehr verwendet; der Report ist keine Sicherheitsgrenze. Die SSRS-Ordnerberechtigungen auf die Reports sind damit die eigentliche Zugriffskontrolle und müssen auf die berechtigte Personengruppe beschränkt werden.
- **Kein persönliches Konto verwenden.** Ein persönliches Admin-Konto führt dazu, dass alle Report-Benutzer mit dessen Rechten arbeiten, Audits auf die falsche Person zeigen und die Reports nach jeder Kennwortänderung oder Kontosperre ausfallen. Stattdessen ein **dediziertes Dienstkonto** (z. B. `DOMÄNE\svc_ssrs_monitoring`) verwenden.
- **Least Privilege:** Das Konto benötigt Lesezugriff auf die CMS-Tabellen und auf den Zielservern nur die für die Monitoring-Abfragen erforderlichen Rechte (beispielsweise `VIEW SERVER STATE`, `VIEW ANY DEFINITION` bzw. ab SQL Server 2022 `VIEW SERVER PERFORMANCE STATE`/`VIEW SERVER SECURITY STATE`, Lesezugriff in `msdb` für Job-Reports). Kein `sysadmin`, sofern nicht zwingend erforderlich; die genauen Rechte mit dem DBA anhand der Reports abstimmen.
- **Kennwortpflege:** Die Kennwörter liegen verschlüsselt in der ReportServer-Datenbank. Bei Kennwortrotation müssen `CMS` und alle 18 eingebetteten Datenquellen aktualisiert werden. Den Verschlüsselungsschlüssel des Report Servers sichern.
- **Neue CMS-Server:** Das Dienstkonto braucht dort Login und Rechte, sonst erscheint der Server zwar im Dropdown, der Report schlägt aber fehl.
- **Vorteil:** Mit gespeicherten Anmeldeinformationen sind auch Abonnements, Snapshots und zeitgesteuerte Ausführungen möglich, die mit integrierter Sicherheit nicht funktionieren.

### Alternative: Abgefragte Anmeldeinformationen

Wenn jeder Benutzer mit seinem eigenen Konto zugreifen soll, ohne dass Delegation eingerichtet ist, können die Datenquellen auf **Vom Benutzer abgefragte Anmeldeinformationen** mit **Als Windows-Anmeldeinformationen verwenden** gestellt werden. Dann fordert SSRS beim Aufruf Benutzername und Kennwort an. Dies ist sicherer hinsichtlich der Berechtigungen, aber weniger komfortabel; Abonnements sind damit nicht möglich, und bei Drillthrough-Verlinkungen kann eine erneute Eingabe nötig sein.

### Langfristige Lösung

Kerberos-Constrained-Delegation einrichten (Abschnitt 3) und anschließend alle Datenquellen auf **Windows-integrierte Sicherheit** zurückstellen. Dann arbeitet jeder Benutzer wieder mit seiner eigenen AD-Identität und seinen eigenen SQL-Rechten.

## 4. Reports bereitstellen

1. Alle RDL-Dateien gemeinsam in einen SSRS-Ordner hochladen; die Reportnamen ohne `.rdl` unverändert lassen, damit relative Drillthrough-Verlinkungen funktionieren.
2. Die gemeinsame Datenquelle `CMS` zuordnen und deren Verbindung prüfen.
3. Die eingebettete Datenquelle `master` und deren Authentifizierung bei jedem Report kontrollieren.
4. `Main Server Dashboard` öffnen und einen Server auswählen. Es ist absichtlich kein Standardserver hinterlegt, um nicht automatisch Produktionsabfragen zu starten.
5. Nach der Auswahl den Report mit **Bericht anzeigen / View Report** ausführen.

Die bisherigen Kontextparameter wurden nicht entfernt. Anders als SSMS liefert das Webportal keine Object-Explorer-Kontextwerte automatisch. Nicht benötigte nullable Parameter können auf NULL gesetzt werden. Datenbank- und Objektreports vorzugsweise über die Dashboard-Verlinkungen öffnen, damit `DatabaseName` beziehungsweise Objektwerte übergeben werden. Bei direktem Aufruf die benötigten Werte selbst setzen. Es wurde kein zusätzliches Datenbank- oder Job-Dropdown eingebaut.

Bei vorhandenen Deployments können gespeicherte Parameter- und Datenquelleneinstellungen die RDL-Vorgaben überlagern. Nach dem erneuten Hochladen insbesondere den Pflichtparameter `ServerName`, seine verfügbaren Werte und die Datenquellen kontrollieren.

## 5. Abnahmetests in der Umgebung

- Das Dropdown zeigt die CMS-Registrierungen mit ihren Gruppen an.
- Server A auswählen: Die Serverinformationen im Dashboard müssen zu A gehören.
- Server B auswählen und erneut ausführen: Die Serverinformationen müssen zu B gehören.
- Vom Dashboard einen Datenbankreport öffnen: Serverauswahl und Datenbankname müssen erhalten bleiben.
- Weitere Verlinkungen, etwa zu Server Performance, Jobs und Index/Statistics, prüfen.
- Eine neue CMS-Registrierung hinzufügen und den Report neu öffnen: Der Eintrag muss ohne RDL-Änderung erscheinen. Bereits geöffnete Seiten oder gecachte Parameterlisten können einen erneuten Aufruf erfordern.
- Mit integrierter Sicherheit: Mit einem AD-Konto ohne Berechtigung auf einem Zielserver prüfen, dass der Report keinen Zugriff erhält. Mit gespeicherten Anmeldeinformationen (Abschnitt 3a): Prüfen, dass Benutzer ohne SSRS-Ordnerberechtigung die Reports nicht öffnen können.
- Für den Identitätsnachweis unter derselben SSRS-Datenquellenkonfiguration eine separate Diagnoseabfrage ausführen:

```sql
SELECT
    @@SERVERNAME AS ConnectedServer,
    ORIGINAL_LOGIN() AS OriginalLogin,
    SUSER_SNAME() AS EffectiveLogin;
```

Die Ergebnisse müssen den gewählten Server und die erwartete Identität zeigen: bei integrierter Sicherheit das AD-Konto des Benutzers, bei gespeicherten Anmeldeinformationen das hinterlegte Dienstkonto. Ein erfolgreicher lokaler Report-Builder-Test allein bestätigt keine funktionierende Delegation im Webportal, da dort nur ein Hop stattfindet.

Lokale Strukturprüfungen ersetzen keinen SSRS-Ausführungstest: SQL-Versionen, DMV-Berechtigungen, CMS-Zugriff, Netzwerk und Kerberos müssen in der Zielumgebung geprüft werden. Live-AD-SSO ist für interaktive Aufrufe vorgesehen; Abonnements und zeitgesteuerte Ausführungen benötigen gespeicherte Anmeldeinformationen (Abschnitt 3a).
