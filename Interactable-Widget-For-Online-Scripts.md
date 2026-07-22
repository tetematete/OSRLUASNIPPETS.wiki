# Interactable Widget For Online Scripts
Does what it says on the tin, wrapper to make a moveable and interactable window for online scripts. I plan to add resizing, title bar, basically just your standard app window flags eventually, but that's a future me problem.

1. Paste the snippet at the top of your code/before when you plan to use it.
2. Start a new window by calling `local newWindow = onlineWindow.make(windowID, windowInitialPosition, windowSize, noPadding, Transparent)`
3. Call `newWindow:window(function() --[[Insert whatever UI stuff you want here]] end)` inside of `function script.drawUI() end`
4. Profit.

```lua
    --=================================================================================================================
    --                                  Online Window Maker Class
    --=================================================================================================================
    --#region
    local onlineWindow = class('onlineWindow')

    ---Makes an interactable window for online scripts.
    ---@param id string @Window ID, has to be unique within your script.
    ---@param pos vec2 @Window Initial Position
    ---@param wsize vec2 @Window size.
    ---@param noPadding boolean @Disables window padding. Default value: `false`.
    ---@param transparent boolean @Whether window should be transparent
    ---@overload fun(id: string, pos: vec2, wsize: vec2, noPadding: boolean, transparent: boolean)
    function onlineWindow.initialize(self, id, pos, wsize, noPadding, transparent)
        self.id = const(id)
        self.winSettings = ac.storage({
            windowPos = pos,
            windowSize = wsize
        }, self.id)
        self.transparent = const(transparent)
        self.noPadding = const(noPadding)

        self.size = const(wsize)
        self.dragging = false
        self.startPos = vec2()
        self.move = function ()
            if ui.windowHovered() then
                if ui.isMouseDragging(ui.MouseButton.Left) and not self.dragging --[[and not betterFlagSettings.flagWindowPinned ]]then
                    self.startPos = ui.windowPos()
                    self.dragging = true
                end            
            end
            if self.dragging and ui.mouseDragDelta(ui.MouseButton.Left) ~= vec2(0, 0) then
                self.winSettings.windowPos = self.startPos + ui.mouseDragDelta()
            else
                self.dragging = false
            end
        end
        self.window = function(s, content)
            
            if s.transparent then
                ui.transparentWindow(s.id, s.winSettings.windowPos, self.size, self.noPadding, true, function ()
                    self.move()
                    content()
                end)
            else
                ui.toolWindow(s.id, s.winSettings.windowPos, self.size,self.noPadding, true, function ()
                    self.move()
                    content() 
                end)
            end
        end
        
    end
    onlineWindow.make = class.emmy(onlineWindow, onlineWindow.initialize)
    --#endRegion
```