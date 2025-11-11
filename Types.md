# Types

| Name | Definition |
|------|-------------|
| `Background` | `pg.Color \| pg.Surface` |
| `TileIdentifier` | `tuple[int, int] \| tuple[int, int, int] \| tuple[int, int, int, int] \| pg.Color \| str` |
| `callableLike` | `types.FunctionType \| types.BuiltinFunctionType \| types.MethodType` |
| `AnyObject` | `Protocol` with `__getattr__(self, name: str) -> Any` |
