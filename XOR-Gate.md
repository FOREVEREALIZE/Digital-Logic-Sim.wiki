Gate Type: Player-made

Gate Input Count: 2

Gate Output Count: 1

Gate Truth Table:

| A | B | OUT |
|---|---|-----|
| 0 | 0 |  0  |
| 0 | 1 |  1  |
| 1 | 0 |  1  |
| 1 | 1 |  1  |

Gate Wiring:

           ╔═══╗
           ║ B ║
           ╚═══╝
             ↓
    ╔═══╗   ╔══════════╗
    ║ A ║ → ║ AND Gate ║
    ╚═══╝   ╚══════════╝
             ↓
            ╔══════════╗   ╔═════╗
            ║ NOR Gate ║ → ║ OUT ║
            ╚══════════╝   ╚═════╝
             ↑
    ╔═══╗   ╔══════════╗
    ║ A ║ → ║ NOR Gate ║
    ╚═══╝   ╚══════════╝
             ↑
            ╔═══╗
            ║ B ║
            ╚═══╝