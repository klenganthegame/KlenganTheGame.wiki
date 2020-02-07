# Beschreibung
CollisionLayer dienen zur Organisation der Kollisionen im Spiel. Mit ihrer Hilfe kann bestimmt werden, mit welchem Layer ein Body(Area, KinematicBody,...) Kollisionen **erkennt**. Zudem lässt sich das Objekt auch eben diesen Gruppen zuteilen.

## Setzen der Layer
Ist eine Body-Szene ausgewählt, können Layer und Mask man im Inspektor unter _PhysicsBody2D > Collision_ gesetzt werden.

## Benennen der Layer
Unter _Projekt > Allgemein > Layer Names > 2d Render_

##Ein Beispiel:
* Klengan ist logischerweise im Layer `player`. 
* Er muss mit der Welt kollidieren, um nicht herunter zu fallen. Deshalb scannt er das Layer `world` und erkennt dort Kollisionen. 
* Er soll aber an Gegnern vorbeilaufen können. Wären deren Kollisionen auch im Layer `world` würde Klengan mit ihnen kollidieren, er könnte nicht vorbei. Deshalb benötigen die Gegner ein gesondertes Layer.


# Collision Layer
Hierin befindet sich der Body. Das heißt, wenn ein anderer Body dieses Layer scannt, würde es eine Kollision mit dem Body erkennen (falls es eine gibt).

# Collision Mask
In diesen Layern sucht der Body nach Kollisionen.


# Unsere CollisionLayer
## 1. world 
Beinhaltet Böden und Kollisionen statischer Objekte im Level
## 2. player
Hier befindet sich nur Klengan
## 3. interactable
Hier befinden sich alle Areas, mit denen Interagiert werden kann
## 4. enemy
Hier befinden sich die Gegner