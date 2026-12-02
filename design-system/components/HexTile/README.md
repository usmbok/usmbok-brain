# HexTile

Six-sided, flat-top hexes as on the USMBOK map. For now hexes use blue hues only: a dark blue fill (`hex-fill`, the domain centre in `hex-centre`) with a USMBOK cyan outline (`hex-line`). Petals shade from `hex-fill` toward `hex-fill-hi` by statement count, staleness or draft share. A selected or matching hex takes the brighter `hex-line-hi` outline.

Labels always fit inside the hex: the area code, a name of up to three lines and a count, each shrunk until it fits. A domain is a centre hex with six area petals, starting at the top and going clockwise. A seventh area adds a petal ring rather than breaking the flower.
