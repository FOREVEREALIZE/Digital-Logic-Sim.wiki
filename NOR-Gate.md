Gate Type: Player-made

Gate Input Count: 2

Gate Output Count: 1

Gate Truth Table:

| A | B	| OUT |
|---|---|-----|
| 0 | 0	|  1  |
| 0 | 1	|  0  |
| 1 | 0	|  0  |
| 1 | 1	|  0  |

Gate Wiring:

    ╔═══╗
    ║ A ║
    ╚═══╝
      ↓
    ╔═════════╗   ╔══════════╗   ╔═════╗
    ║ OR Gate ║ → ║ NOT Gate ║ → ║ OUT ║
    ╚═════════╝   ╚══════════╝   ╚═════╝
      ↑
    ╔═══╗
    ║ B ║
    ╚═══╝