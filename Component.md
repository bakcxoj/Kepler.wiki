Components hold the data that describes each entity. It is often used as a label to show possession of a given trait. Examples: position, velocity, rotation, mesh, transparency, mass, size, etc.

## C++

### Implement

```cpp
entity.AddComponent(new PositionComponent(x, y));
```

### Create
```cpp
class PositionComponent : public Component {
public:
  // Data
  Vec3 position;
  // Constructor
  PositionComponent(Vec3 position) : position(position){};
};
```

## Lua

### Implement

```lua
entity.AddComponent(PositionComponent:New(x, y))
```
