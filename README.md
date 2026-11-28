# Connect Four – Blazor

A two-player Connect Four game built with Blazor (.NET 10).

It's based on the Microsoft Learn module [Build a Connect Four game with Blazor](https://learn.microsoft.com/en-us/training/modules/dotnet-connect-four/), with one additional feature and one bug fix.

## Features

- 6 × 7 board with a drop animation for each piece
- Turn indicator, winner and tie detection, and error messages (for example, "Column is full")
- Reset button when the game ends
- Board and player colors set with component parameters

## Additional feature: list of moves

Below the board, a **Moves** panel shows every move in the current game, in order:

```
Moves (3)
1. ● Player 1 → column 4
2. ● Player 2 → column 4
3. ● Player 1 → column 5
```

- Each move is stored as a C# `record` (`Move(Number, Player, Column)`) in a `List<Move>`.
- A move is added only after `GameState.PlayPiece()` succeeds, so illegal moves (a full column) are not recorded.
- The colored dot uses the same CSS variables as the game pieces, so it matches the player's color.
- The list clears when the game is reset and scrolls during long games.

## Bug fix: one game per browser tab

The original module registers `GameState` as a **singleton**, so all browser tabs share one game, and opening a new tab resets the game in the other tabs. I changed it to **scoped** (`AddScoped<GameState>()`), so each tab (Blazor circuit) has its own game.

## Technologies

- .NET 10, Blazor Web App (Interactive Server render mode)
- C#, Razor components, CSS isolation

## How to run

Requirements: [.NET 10 SDK](https://dotnet.microsoft.com/download)

```bash
git clone https://github.com/cvargas306/connect-four-blazor.git
cd connect-four-blazor
dotnet run --launch-profile https
```

Then open https://localhost:7xxx (the URL is shown in the terminal).

## Author

Carlos Vargas Badilla · Costa Rica