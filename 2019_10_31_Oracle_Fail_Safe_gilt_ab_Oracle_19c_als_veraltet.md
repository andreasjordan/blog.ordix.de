# Oracle Fail Safe gilt ab Oracle 19c als „veraltet"

Autor: Andreas Jordan (anj@ordix.de)

Veröffentlicht unter: https://blog.ordix.de/oracle-fail-safe-gilt-ab-oracle-19c-als-veraltet

Erschienen: Oktober 2019 · Aktualisiert: September 2026

Es gibt noch einige Kunden, die ihre Oracle Instanzen unter Windows und zudem innerhalb eines Windows Failover Clusters betreiben. Dabei setzen sie Oracle Fail Safe ein, um die benötigten Cluster-Ressourcen korrekt zu konfigurieren.

In den Release Notes zu Oracle 19c wird diese Komponente nun erstmals als „veraltet" („deprecated") bezeichnet, aber natürlich zunächst noch supported. Wann Oracle Fail Safe dann auch aus dem Support genommen wird, ist wie immer ungewiss, aber die betroffenen Kunden sollten sich schon jetzt Gedanken über Alternativen machen. Oracle selbst empfiehlt in seiner Dokumentation den Einsatz von Oracle RAC One Node oder von Oracle Database Standard Edition High Availability.

Beachten Sie dabei den Lizenzunterschied: Oracle Fail Safe war lizenzkostenfrei nutzbar. Oracle RAC One Node ist dagegen eine kostenpflichtige Option der Enterprise Edition, während Oracle Database Standard Edition High Availability in der Standard Edition enthalten ist und daher für viele der betroffenen Umgebungen die naheliegendere Alternative darstellt.

**Nachtrag (September 2026):** Die Frage nach dem Ende des Supports ist inzwischen beantwortet. Mit Oracle Database 21c wurde Oracle Fail Safe desupported; die Komponente ist auch in den nachfolgenden Versionen nicht zurückgekehrt.

Gerne unterstützen wir Sie bei der Analyse der für Sie in Frage kommenden Alternativen.

Quelle:

https://docs.oracle.com/en/database/oracle/oracle-database/19/ntqrf/deprecation-of-oracle-fail-safe.html
