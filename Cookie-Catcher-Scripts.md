# Cookie Catcher — Scratch scripts

This is the readable Scratch block logic for the game.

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
    repeat until <<touching [Catcher v]?> or <(y position) < (-170)>>
        change y by (-5)
    end
    if <touching [Catcher v]?> then
        change [Score v] by (1)
    end
end
```

The cookie respawns at a random position after each catch or miss.
