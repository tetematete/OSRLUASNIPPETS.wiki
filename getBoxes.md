Returns a table with all the start, pit, hotlap start boxes and their position, name, look, raw transform, and AABB. also just the node itself incase you want other things

```lua
---returns a table with various start boxes
---@param type string? @"start", "pit", "hotlap", defaults to start
---@return table
function getBoxes(type)
  local boxType = "START"
  if type == "pit" then
    boxType = "PIT"
  elseif type then
    boxType = "HOTLAP_START"
  end
  local sceneRoot = ac.findNodes("sceneRoot:yes")
  local sceneBoxes = sceneRoot:findNodes(string.format("AC_%s_?", boxType))
  local box = {}
  for i = 1, sceneBoxes:getChildrenCount() do
    box[i]             = {}
    local node         = sceneRoot:findNodes(string.format("AC_%s_%d", boxType, i - 1))
    box[i].node        = node
    box[i].name        = node:name(1)
    box[i].pos         = node:getPosition()
    box[i].look        = node:getLook()
    box[i].hitbox      = node:getStaticAABB()
    box[i].Transform3D = node:getTransformationRaw()
  end
  return box
end
```

you can then iterate over the table something like this:
```lua
local boxes = getBoxes("start")

function script.draw3D(dt)
  for index, box in ipairs(boxes) do
    render.debugText(box.pos, box.name)
    render.debugArrow(box.pos, box.pos+box.look, 1)
  end
end
```
for this result:
<img width="1318" height="620" alt="image" src="https://github.com/user-attachments/assets/57355730-2225-4f11-b073-b96c4b573035" />
