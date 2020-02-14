# States
## Idle
Der Idle State, wenn Klengan keine Eingabe bekommt und keine Kräfte (bis auf Schwerkraft) auf ihn wirken.
## Move
Bewegung entlang der x-Achse (& Schwerkraft Einfluss)
## Jump
Ein normaler Sprung. Das von Unten durch Böden springen wird durch One Way Collisions der CollisionBodies realisiert.
## Stagger
Wird aufgerufen, wenn Klengans Dialog-Box geöffnet ist. Klengan bewegt sich währenddessen gar nicht.
## Sneak
Ähnlich zum Move-State, jedoch ist die Bewegunsgeschwindigkeit verringet. Während man in diesem Zustand ist wird die Stabilo-Leiste aufgeladen.
## Attack
**(WIP)** Es wird nach attackierbaren Objekten gesucht und ein Angriff durchgeführt.
## Dash
Steht Klengan bei voller Stabilo-Leiste auf dem Boden, wird ein hoher Sprung ausgeführt. Wird Shift im Sprung/ in der Luft gedrückt, wird ein Stomp ausgeführt (Klengan sinkt schnell zum Boden).
## DoubleJump
Befindet sich Kengan im Jump-State kann ein zweiter kleinerer Jump ausgeführt werden.