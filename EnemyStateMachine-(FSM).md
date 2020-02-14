# States
## Idle
Der Status, wenn der Gegner Klengan nicht gefunden hat und nicht verfolgt. Evtl. kommen hier noch zufällige Bewegungen.
## Move
Der Gegner verfolgt Klengan. Wird gestartet und verlassen wenn der Spieler erkannt/verloren wurde.
## Jump
Random Sprung, während der Spieler weiter verfolgt wird. So kann Klengan auch über dem Boden (irgendwann) errecht werden.
## Attack
(WIP) Attackiert Den Spieler (wenn dieser in Attacken-Reichweite ist)
## Damage
(WIP) Stößt den Gegner in Attackenrichtung weg.



# Zusätzliche Funktionen/Signale
### `_on_Player_detected(_player, _entered)`
Wird auf den aktuellen State aufgerufen, wenn der Spieler in Detection-Range ist. Im Gegner wird eine Referenz (`focused_body`) auf ihn erstellt.

### `_on_Player_attackable(_player, _attackable)`
Wird auf den aktuellen State aufgerufen, wenn der Spieler in der Reichweite der Attacken ist. Im Gegner wird ein Boolean (`can_attack_player`) entsprechend `_attackable`.