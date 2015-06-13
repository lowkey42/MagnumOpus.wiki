Phase 1: Execute: emmake cmake ../magnum_opus -DCMAKE_BUILD_TYPE=Release -DEMSCRIPTEN=1 && make

Phase 2: ???

Phase 3: Profit

Anmerkungen
* cmake muss manchmal zweimal aufgerufen werden (fehlendes zlib)
* Der Aufruf von cmake kopiert die Resourcen aus assets!
* Der fertige Build besteht aus:
  * MagnumOpus.data
  * MagnumOpus.html
  * MagnumOpus.html.mem
  * MagnumOpus.js
