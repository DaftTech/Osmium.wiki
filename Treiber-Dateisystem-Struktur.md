Treiber und Dateisystem sind aus irgendeinem Grund in Osmium verschmolzen.
Die Kommunikation zu Treibern findet über RPC's statt, 4 an der Zahl: Modify, Write, Read, Call

Ein Treiber registriert zunächst die 4 Methoden als RPC Handler und registriert sich dann selbst, dabei werden im Kernel einem Treibernamen (char*) eine TreiberID (relativ unwichtig) und die 4 Methoden zugeteilt.

Modify, Write und Read werden vom Kernel zu einer bestimmten resourceID aufgelöst, die der Treiber vorher mit register_path registriert, der Treiber darf davon ausgehen dass Modify, Write und Read nur mit einer gültigen resourceID (RPC arg0) aufgerufen werden, da der Kernel nur bei gültigen Dateien den Treiber auslösen kann.

Eine Sonderposition nimmt Call ein. Diese Methode kann per fCall auf einem beliebigen Treiber, mit beliebigen Daten ausgeführt werden. Die Methode Call ist notwendig um z.B. dem Treiber mitzuteilen eine bestimmte Datei zu erstellen, oder um Treiberinformationen abzufragen.

Eine Sonderposition unter den Treibern nimmt der init / initrfs Treiber ein, dieser implementiert nur 2 der Methoden, nämlich Read und Call, per Read kann jede beliebige Datei die aus der initrfs.tar extrahiert wurde wahlfrei gelesen werden. Call ist ein Callback, damit von init gestartete Treiber dem init-Thread mitteilen können, dass ihre initialisierung vollständig ist.