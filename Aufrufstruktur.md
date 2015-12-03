Aufrufe an eine einzelne Resource/Datei erfolgen mit `fRead`, `fWrite `und `fModify`.

`fRead/Write/Modify(char* path, struct driver_data* (PAGE!!))`
Die Aufrufe für diese Funktionen bestehen aus einem `char* path` und einem `struct driver_data*` welcher mit **palloc()** als ganze Page alloziert werden muss. Diese struct driver_data Page wird vom Kernel in den Zieltreiber gemappt, damit dieser direkt darauf schreiben kann. Längenparameter und Daten sind vor dem Aufruf im `struct driver_data*` zu setzen.

Aufrufe an einen Treiber mit `fCall`

`fCall(char* driverName, int callID, struct driver_data*)`
Die Aufrufe an `fCall` bestehen aus einem Treibernamen einer `callID` und einem `PAGE*` (als `struct driver_data`, aber beliebig nutzbar). Die `callIDs` und entsprechenden `driver_data` Formate sind der jeweiligen Treiber-Dokumentation zu entnehmen.
Nur wenige Calls (zurzeit CREATE) sind standardisiert.