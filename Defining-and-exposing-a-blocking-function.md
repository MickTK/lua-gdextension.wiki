# Blocking function
A blocking function is a function that halts the execution of the current thread.

There is no such concept in Lua, but we can emulate this behavior using a **Lua coroutine**.

The following example shows one possible approach:

```gdscript
extends Node

var lua := LuaState.new()
var coroutine: LuaCoroutine = null

func _ready() -> void:
  lua.open_libraries(LuaState.GODOT_VARIANT)
  lua.globals.clear()
  lua.open_libraries(LuaState.LUA_COROUTINE)
  lua.globals.print = print
  # Blocking function
  lua.globals.sleep = func(secs: float) -> BlockingFunction: # exposed function
    return BlockingFunction.new(
      func() -> void: # inner function
        await get_tree().create_timer(secs).timeout
    )

  lua.do_string("""
  function main()
    print("First")
    coroutine.yield(sleep(2)) -- sleep for 2 seconds
    print("Second")
    return 0
  end
  """)

  coroutine = LuaCoroutine.create(lua.globals.main)
  if coroutine != null:
    var result = null
    while coroutine.status == LuaCoroutine.STATUS_YIELD:
      result = coroutine.resume(result)
      if result is LuaError:
        break
      elif result is BlockingFunction:
        result = await result.execute()
    print(result)

class BlockingFunction:
  var _fn: Callable = func() -> void: pass

  func _init(fn: Callable) -> void:
    _fn = fn

  func execute() -> Variant:
    return await _fn.call()
```

In practice, the idea is to return a custom value using **coroutine.yield**, and then process that value afterward.  

In this example, a wrapper class is used. The wrapper is initialized with the blocking function and then executed by the main **GDScript** process.

## Note
This is only an example. You are free to implement it in a different way.
