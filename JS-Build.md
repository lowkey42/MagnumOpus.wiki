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


== SDL2_mixer ==
Um gegen SDL2_mixer zu linken müssen folgende Modifikationen vorgenommen werden:
* USE_SDL_MIXER zu /usr/lib/emscripten/src/settings.js hinzufügen (analog zu USE_SDL_IMAGE)
* Port in /usr/lib/emscripten/tools/ports anlegen
  * __init__.py: sdl_mixer in import und ports-Liste
  * sdl_mixer.py mit folgendem Inhalt:
```python
import os, shutil, logging

TAG = '2.0.0'

def get(ports, settings, shared):
  if settings.USE_SDL_MIXER == 2:
    sdl_build = os.path.join(ports.get_build_dir(), 'sdl2')
    assert os.path.exists(sdl_build), 'You must use SDL2 to use SDL2_mixer'
    ports.fetch_project('sdl2-mixer', 'http://www.libsdl.org/projects/SDL_mixer/release/SDL2_mixer-' + TAG + '.zip')
    def create():
      logging.warning('building port: sdl2-mixer')
      shutil.copyfile(os.path.join(ports.get_dir(), 'sdl2-mixer', 'SDL2_mixer-' + TAG, 'SDL_mixer.h'), os.path.join(ports.get_build_dir(), 'sdl2', 'include', 'SDL_mixer.h'))
      shutil.copyfile(os.path.join(ports.get_dir(), 'sdl2-mixer', 'SDL2_mixer-' + TAG, 'SDL_mixer.h'), os.path.join(ports.get_build_dir(), 'sdl2', 'include', 'SDL2', 'SDL_mixer.h'))
      srcs = 'dynamic_flac.c dynamic_mod.c dynamic_mp3.c effect_position.c effect_stereoreverse.c load_aiff.c load_ogg.c mixer.c music_cmd.c music_mad.c music_modplug.c playmus.c wavestream.c dynamic_fluidsynth.c dynamic_modplug.c dynamic_ogg.c effects_internal.c fluidsynth.c load_flac.c load_voc.c music.c music_flac.c music_mod.c music_ogg.c playwave.c'.split(' ')
      commands = []
      o_s = []
      for src in srcs:
        o = os.path.join(ports.get_build_dir(), 'sdl2-mixer', src + '.o')
        commands.append([shared.PYTHON, shared.EMCC, os.path.join(ports.get_dir(), 'sdl2-mixer', 'SDL2_mixer-' + TAG, src), '-O3', '-s', 'USE_SDL=2', '-o', o, '-w'])
        o_s.append(o)
      shared.safe_ensure_dirs(os.path.dirname(o_s[0]))
      ports.run_commands(commands)
      final = os.path.join(ports.get_build_dir(), 'sdl2-mixer', 'libsdl2_mixer.bc')
      shared.Building.link(o_s, final)
      return final
    return [shared.Cache.get('sdl2-mixer', create)]
  else:
    return []

def process_args(ports, args, settings, shared):
  if 'USE_SDL_MIXER' in settings.attrs:
    if settings.USE_SDL_MIXER == 2:
      get(ports, settings, shared)
      args += ['-Xclang', '-isystem' + os.path.join(shared.Cache.get_path('ports-builds'), 'sdl2-mixer', 'include')]
  return args

def show():
  return 'SDL2_mixer (zlib license)'
```