A new C++ serialization interface was added in v0.0.4-a.11. This new interface makes it very easy to map out binary structures from `objlibs`. Using tools like `ImHex` and `HxD` a matching C++ structure can be written to match the binary layout with some basic Thumper reverse engineering knowledge.

See the [Thumper Wiki](https://thumper.anthofoxo.xyz/) for more details.

To use this new interface:
1. Map out your structure
1. `#include "au_serial.hpp"`
1. Make your structure inherit the `aurora::Serializable` interface.
1. Implement the `void serialize(aurora::Serializer&)` function.
1. Declare your fields using the `AU_FIELD` macro.

The implementation will handle the details of serializing and de-serializing the object via this interface.

Example:

```cpp
#include "au_serial.hpp"

struct Example : public aurora::Serializable {
    std::uint32_t value1;
    std::uint32_t value2;
    std::string title;

    void serialize(aurora::Serializer& a) override {
        AU_FIELD(a, value1);
        AU_FIELD(a, value2);
        AU_FIELD(a, title);
    }
};
```