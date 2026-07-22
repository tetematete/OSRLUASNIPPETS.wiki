# Safer Online Event
Online events are quite limited when sent without UDP/TCP, which is a feature that only assettoserver has at the time of writing this. To get around this, and ensure that data is not lost, the following function can be used:

If it detects that a message was rate limited and not sent, it queues it up to retry being sent until it successfully goes through. That way even if two broadcasts were to overlap, the data would go through eventually.
```lua
---@param t table @The table that you would normally pass to the function returned by ac.onlineEvent
function castStatus(t)
    math.randomseed(sim.currentSessionTime)
    if not bcast(t) then
        setInterval(function ()
            if bcast(t) then
                return clearInterval
            end
        end, math.random())
    end
end
```

# Sitrep
ac.OnlineEvent has a parameter to resend data to new connections, however I've noticed these often get lost. This snippet works with the previous to request a status update on anything really from all cars on the server once the script is loaded and can process said data.

```lua
bcast = ac.OnlineEvent({
    req = ac.StructItem.boolean()
}, function (sender, message)
    if message.req then
        castStatus({--[[Your onlinevent layout]]})
    else
        --Whatever your online event would normally do
    end
end)

castStatus({req=true})
```