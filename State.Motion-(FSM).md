# Beschreibung
Ein Template State für einen State von Klengan in dem er sich bewegt oder Kräfte auf ihn wirken.
Die vorhandenen Felder und Funktionen können dafür genutzt werden, um die meisten Bewegungen zu implementieren.
(siehe bereits vorhandene States)

# Felder
### `export var GRAVITY : int = 40`
Die Schwerkraft, die auf Klengan wirkt.

### `export var ACCELERATON : int = 50`
Klengans' Beschleunigung.

### `export var MAX_SPEED : int = 400`
Klengans' maximale Geschwindigkeit.

### `export var JUMP_VELOCITY : int = 1000`
Klengans Sprunghöhe.

### `export var LERP_FACTOR : float = 0.4`
Faktor für das Abbremsen von Klengan. Durch lineare Interpolation wird seine horizontale Geschwindigkeit auf 0 reduziert.

### `var velocity = Vector2()`
Die Kraft die aktuell auf Klengan wirkt, die seine Bewegungsrichtung angibt.

# Methoden
### `enter()`
Holt sich die `velocity` die beim verlassen des letzten States auf Klengan gewirkt hat. So bleiben die Kräfte auf Klengan beim State-Wechsel erhalten.

### `exit()`
Speichert die `velocity` für den nächsten State im Owner.

### `update(_delta)`
Berechnet die Kräfte auf Klengan und wechselt ggf. den State.

### `get_input_direction()`
Erstellt einen Vector, der die Eingabe der Bewegung in x-Richtung angibt (x-Koordinate als `int` zwischen -1 und 1)

### `apply_forces()`
Wirkt zunächst nur die Schwerkraft auf Klengan. Für weitere Kräfte/Bewegungen muss diese Methode in einem abgeleiteten Skript erweitert werden (und es muss dort `.apply_forces()` aufgerufen werden).
Am Beispiel von `move.gd`:
> func apply_forces():
> 	.apply_forces()
> 	apply_horizontal_velocity("walk")

### `apply_horizontal_velocity(_move_anim)`
Berechnet die horizontale Beschleunigung/ das Abbremsen, entsprechen des Inputs.
Bei einer Richtungsänderung die Animation `_move_anim` in Laufrichtung abgespielt.

### `set_ascending(_ascending)`
De-/Aktiviert die Collision von Klegan entsprechend `_ascending`. So kann er von unten beim Springen (`_ascending = true`) durch eine CollisionBox aber fällt (`_ascending = false`) nicht von oben hindurch.