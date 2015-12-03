Treiber und Dateisystem sind aus irgendeinem Grund in Osmium verschmolzen.
Die Kommunikation zu Treibern findet über RPC's statt, 4 an der Zahl: `fModify`, `fWrite`, `fRead`, `fCall`

Ein Treiber registriert zunächst die 4 Methoden als RPC Handler und registriert sich dann selbst, dabei werden im Kernel einem Treibernamen (`char*`) eine TreiberID (`int`, Kernel Intern) und die RPC-IDs der 4 Methoden zugeteilt.

`fModify`, `fWrite` und `fRead` werden vom Kernel durch den `char* path` zu einer bestimmten `resourceID` aufgelöst, die der Treiber vorher mit `register_path` registriert, der Treiber darf davon ausgehen dass `fModify`, `fWrite `und `fRead` nur mit einer gültigen `resourceID (RPC arg0)` aufgerufen werden, da der Kernel nur bei gültigen Dateien den Treiber auslösen kann.

Eine Sonderposition nimmt `fCall` ein. Diese Methode auf einem beliebigen Treiber, mit beliebigen Daten ausgeführt werden. Die Methode Call ist notwendig um z.B. dem Treiber mitzuteilen eine bestimmte Datei zu erstellen, oder um Treiberinformationen abzufragen.

Eine Sonderposition unter den Treibern nimmt der **init / initrfs** Treiber ein, dieser implementiert nur 2 der Methoden, nämlich Read und Call, per Read kann jede beliebige Datei die aus der _initrfs.tar_ extrahiert wurde wahlfrei gelesen werden. `fCall` ist ein Callback, damit von **init** gestartete Treiber dem **init**-Thread mitteilen können, dass ihre Initialisierung vollständig ist.