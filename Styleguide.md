Basierend auf:
* http://www.stroustrup.com/JSF-AV-rules.pdf
* http://www.amazon.de/Effective-Modern-Specific-Ways-Improve/dp/1491903996

# Bezeichner
|   	|   	|
|---	|---	|
|namespaces                       | ein einzelnes kurzes Wort oder Abkürzung, e.g. renderer, core, game   |
|classes                          | ein oder mehrere Wörter in Upper_snake_case                           |
|functions und variables          | ein oder mehrere Wörter in snake_case                                 |
|file (header)                    | snake_case.hpp                                                        |
|file (source)                    | snake_case.cpp                                                        |
|file (template source)           | snake_case.hxx                                                        |
|private/protected members        | _snake_case                                                           |
|getter                           | auto snake_case()const noexcept {return _snake_case;}                 |
|                                 | auto snake_case()const noexcept -> float {return _snake_case;}        |
|                                 | const auto& snake_case()const noexcept {return _snake_case;}          |
|                                 | auto& snake_case()noexcept {return _snake_case;}                      |
|setter                           | void snake_case(float v) noexcept {_snake_case=v;}                    |
|global constants/ enum values    | example_constant                                                      |
|template variables               | PascalCase                                                            |
|counter variables (numeric)      | i, j, k, ...                                                          |
|counter variables (container)    | e oder erstes Zeichen des Typs                                        |
|macros                           | YELLING_SNAKE_CASE                                                    |

# Weitere Richtlinien
* `#pragma once` statt Header-Guards
* `using` statt `typedef`
* `make_unique` & `make_shared statt` statt new
* almost always auto
* range-based-for statt normaler for-Schleife
* Reihenfolge innerhalb von Klassen: public, friends, protected, private
* darin jeweils er static vor non-static, variablen vor Methoden & Konstruktoren/Operatoren vor Methoden
* { in der selben Zeile wie class/if/while/...
* Methoden als const, wenn möglich
* Methoden sollten entweder public & non-virtual oder virtual & non-public sein
* Überschriebene Methoden immer als override markieren
* noexcept verwenden, wenn nie eine Exception auftreten darf
* <algorithm> verwenden, wenn möglich

# Beispiel
```C++
#pragma once
#include <glm/glm.hpp>

namespace core {
namespace renderer {

    class Camera {
        public:
            Camera(glm::vec2 screen_size, glm::vec2 position=glm::vec2(), float zoom = 1.f)noexcept;

            void move(glm::vec2 offset)noexcept {_position+=offset;}
            void position(glm::vec2 pos)noexcept {_position=pos;}
            auto position()const noexcept {return _position;}

            void zoom(float z)noexcept {_zoom=z;}
            auto zoom()const noexcept {return _zoom;}

            auto vp()const noexcept -> const glm::mat4&;

            auto to_screen_coord(glm::vec2 world_pos)const -> glm::vec2;
            auto to_world_coord(glm::vec2 screen_pos)const -> glm::vec2;

        private:
            glm::vec2 _position;
            float _zoom;
            const glm::mat4 _proj;
            mutable glm::mat4 _vp;
            mutable bool _dirty;
    };
}
}
```