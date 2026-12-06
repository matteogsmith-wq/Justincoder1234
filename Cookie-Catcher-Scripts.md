# Cookie Catcher — Scratch scripts

These are the actual game scripts written out as readable Scratch block logic.

## Sprite: Catcher

**Mouse movement**
```scratch
when green flag clicked
forever
    go to x: (mouse x) y: (-145)
end
```

**Keyboard movement**
```scratch
when green flag clicked
forever
    if <key [right arrow] pressed?> then
        change x by (8)
    end
    if <key [left arrow] pressed?> then
        change x by (-8)
    end
end
```

## Sprite: Cookie

**Falling and scoring**
```scratch
when green flag clicked
set [Score v] to (0)
forever
    go to x: (pick random (-220) to (220)) y: (170)
    repeat until <(y position) < (-170)>
        change y by (-5)
        if <touching [Catcher v]?> then
            change [Score v] by (1)
            stop [this script v]
        end
    end
end
```

**Important:** Put the cookie's falling loop in one script and use a separate forever loop for spawning if you want to keep the sprite running continuously. The packaged `.sb3` is the importable Scratch project; this file is the readable script listing in the repository.
