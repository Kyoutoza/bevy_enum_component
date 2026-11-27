# bevy_enum_component

Enable filtering by enum variant in Bevy queries.  
Use derive macro ```EnumComponent``` instead of bevy's ```Component``` macro.  

Based on [bevy_enum_filter](https://github.com/MrGVSV/bevy_enum_filter) by [MrGVSV](https://github.com/MrGVSV).
[The MIT License](https://github.com/Kyoutoza/bevy_enum_component/blob/main/LICENCE) complies with [bevy_enum_filter](https://github.com/MrGVSV/bevy_enum_filter).  


## using with bevy_ecs crate, instead of bevy crate
```toml
[dependencies]
bevy_enum_component = { git = "https://github.com/Kyoutoza/bevy_enum_component", branch = "0.20" }
```

```rust
use bevy_enum_component::prelude::*;
use bevy_ecs::prelude::*;

fn main() {
    // Clone is required
    // EnumComponent is superset of Component
    #[derive(Clone, Debug, EnumComponent)]
    // default const STORAGE_TYPE for Component implementation is bevy_ecs(bevy::ecs)::component::StorageType::Table
    // if you need to change it, use attribute enum_component(storage_type = bevy_ecs(bevy::ecs)::component::StorageType::SparseSet)
    #[enum_component(storage_type = bevy_ecs::component::StorageType::SparseSet)]
    // default type Mutability for Component implementation is bevy_ecs(bevy::ecs)::component::Mutable
    // if you need to change it, use attribute enum_component(mutability = bevy_ecs(bevy::ecs)::component::Immutable)
    #[enum_component(mutability = bevy_ecs::component::Immutable)]
    enum TestEnum {
        A,
        B {
          v: f64,
        },
        C(i32),
    }

    let mut world = World::new();
    let entity = world.spawn(TestEnum::A).id();

    assert!(world.query_filtered::<Entity, With<Enum!(TestEnum::A)>>().single(&world).is_ok());
    assert!(world.query_filtered::<Entity, With<Enum!(TestEnum::B)>>().single(&world).is_err());

    // Marker Component is removed when TestEnum is removed
    world.entity_mut(entity).remove::<TestEnum>();
    assert!(world.query_filtered::<Entity, With<Enum!(TestEnum::A)>>().single(&world).is_err());
    assert!(world
        .query_filtered::<Entity, Without<Enum!(TestEnum::A)>>()
        .iter(&world)
        .any(|target| target == entity));

    // insert other TestEnum type
    world.entity_mut(entity).insert(TestEnum::B { v: 0.0 });
    assert!(world.query_filtered::<Entity, Added<Enum!(TestEnum::B)>>().single(&world).is_ok());

    // overwritten TestEnum by other variable
    world.entity_mut(entity).insert(TestEnum::C(42));
    assert!(world.query_filtered::<Entity, With<Enum!(TestEnum::B)>>().single(&world).is_err());
    assert!(world.query_filtered::<Entity, Added<Enum!(TestEnum::C)>>().single(&world).is_ok());
}
```

## using bevy crate 
```toml
[dependencies]
bevy_enum_component = { git = "https://github.com/Kyoutoza/bevy_enum_component", branch = "0.20", features = [
  "bevy",
] }
```

## using with custom bundle crate
```toml
[dependencies]
bevy_enum_component = { git = "https://github.com/Kyoutoza/bevy_enum_component", branch = "0.20", features = [
  "ambiguous_import",
] }
```
```rust
/// require to use these type from your custom crate
pub use bevy_custom::prelude::bevy_ecs::{
        component::{Mutable, StorageType},
        lifecycle::{ComponentHook, HookContext},
    };
```

## Bevy Compatibility

| bevy   | bevy_enum_component |
| :----- | -------------------- |
| 0.20.x | 0.20.0 (main branch)          |
| 0.19.x | 0.19.0 ("0.19" branch)          |
| 0.18.x | 0.18.0 ("0.18" branch)          |
| 0.17.x | 0.17.0 ("0.17" branch)          |
| 0.16.x | 0.16.6 ("0.16" branch)          |
| 0.15.x | 0.1.0 ("0.15" branch)          |
