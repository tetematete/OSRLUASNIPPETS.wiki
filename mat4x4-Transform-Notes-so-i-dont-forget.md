```lua
-- Car camera transform is local to the car itself, and is stored in a 4x4 matrix that i only kind of understand ngl
-- Someone smarter pls help
--    transform = mat4x4(
--        vec4(x,y,z, no clue what the last one does tbh),   --First three are Right, Up, Look (I think)
--        vec4(x,y,z, no clue what the last one does tbh),   --Should be normalized
--        vec4(x,y,z, no clue what the last one does tbh),   --Look is backwards for technical reasons dont ask
--        vec4(x,y,z, no clue what the last one does tbh)    --Local Position in metres
--    )
```