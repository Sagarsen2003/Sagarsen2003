# Sagar’s VS Code workspaces

[Major and Recent](Major%20and%20Recent.code-workspace) brings together 12 projects. [All Projects](All%20Projects.code-workspace) includes all 25. Each [individual workspace](Workspaces/) opens one repository. They all share the same local project folders.

## Get started

With Git installed, run these commands in PowerShell from the directory where you want to keep the collection.

```powershell
git clone https://github.com/Sagarsen2003/Sagarsen2003.git
Set-Location Sagarsen2003/workspace
```

Choose a workspace below. For all 25 repositories, change the first line to `$workspace = 'All Projects.code-workspace'`. The loop skips existing folders.

```powershell
$workspace = 'Major and Recent.code-workspace'
$folders = (Get-Content -Raw -LiteralPath $workspace | ConvertFrom-Json).folders
foreach ($folder in $folders) {
    $name = Split-Path -Leaf $folder.path
    if (!(Test-Path -LiteralPath $folder.path)) {
        git clone "https://github.com/Sagarsen2003/$name.git" $folder.path
    }
}
code $workspace
```

You can also open the workspace file directly in VS Code. For a single project, clone just that repository into `Projects/<repository-name>` and open its file under `Workspaces/`. Install dependencies separately for each project.

## Major and recent projects

| Repository | VS Code workspace |
| --- | --- |
| [AlgoVisualize](https://github.com/Sagarsen2003/AlgoVisualize) | [AlgoVisualize.code-workspace](Workspaces/AlgoVisualize.code-workspace) |
| [Docify](https://github.com/Sagarsen2003/Docify) | [Docify.code-workspace](Workspaces/Docify.code-workspace) |
| [NeuroLens](https://github.com/Sagarsen2003/Brain-tumor-detection---analysis-web-system) | [NeuroLens.code-workspace](Workspaces/NeuroLens.code-workspace) |
| [Antarctica X Atlas](https://github.com/Sagarsen2003/antarctica-x-atlas) | [Antarctica X Atlas.code-workspace](Workspaces/Antarctica%20X%20Atlas.code-workspace) |
| [Tickline](https://github.com/Sagarsen2003/Tickline) | [Tickline.code-workspace](Workspaces/Tickline.code-workspace) |
| [LeetCode Solutions](https://github.com/Sagarsen2003/LeetCode-Solved--Problems) | [LeetCode Solutions.code-workspace](Workspaces/LeetCode%20Solutions.code-workspace) |
| [AquaMind](https://github.com/Sagarsen2003/Aqua-Mind) | [AquaMind.code-workspace](Workspaces/AquaMind.code-workspace) |
| [Lumina Music](https://github.com/Sagarsen2003/lumina-music) | [Lumina Music.code-workspace](Workspaces/Lumina%20Music.code-workspace) |
| [RetroLensa](https://github.com/Sagarsen2003/retrolensa) | [RetroLensa.code-workspace](Workspaces/RetroLensa.code-workspace) |
| [Forza Hand Controller](https://github.com/Sagarsen2003/forza-hand-controller) | [Forza Hand Controller.code-workspace](Workspaces/Forza%20Hand%20Controller.code-workspace) |
| [JARVIS](https://github.com/Sagarsen2003/JARVIS) | [JARVIS.code-workspace](Workspaces/JARVIS.code-workspace) |
| [Weathery](https://github.com/Sagarsen2003/weathery-) | [Weathery.code-workspace](Workspaces/Weathery.code-workspace) |

## Other projects

| Repository | VS Code workspace |
| --- | --- |
| [Airline Management System](https://github.com/Sagarsen2003/Airline-Management-System) | [Airline Management System.code-workspace](Workspaces/Airline%20Management%20System.code-workspace) |
| [Flight Announcement System](https://github.com/Sagarsen2003/flight-announcement-system) | [Flight Announcement System.code-workspace](Workspaces/Flight%20Announcement%20System.code-workspace) |
| [Railway Announcement System](https://github.com/Sagarsen2003/railway-announcement-system) | [Railway Announcement System.code-workspace](Workspaces/Railway%20Announcement%20System.code-workspace) |
| [QR Code Generator](https://github.com/Sagarsen2003/QR-Code-Genarator) | [QR Code Generator.code-workspace](Workspaces/QR%20Code%20Generator.code-workspace) |
| [Face Scanner](https://github.com/Sagarsen2003/face-scanner) | [Face Scanner.code-workspace](Workspaces/Face%20Scanner.code-workspace) |
| [To-Do List](https://github.com/Sagarsen2003/To-Do-List-Web-app) | [To-Do List.code-workspace](Workspaces/To-Do%20List.code-workspace) |
| [Calculator](https://github.com/Sagarsen2003/Non-Scientific-Calculator-App) | [Calculator.code-workspace](Workspaces/Calculator.code-workspace) |
| [Drum Kit](https://github.com/Sagarsen2003/Drum-kit) | [Drum Kit.code-workspace](Workspaces/Drum%20Kit.code-workspace) |
| [Simon](https://github.com/Sagarsen2003/Simon-Game) | [Simon.code-workspace](Workspaces/Simon.code-workspace) |
| [Pig Dice Game](https://github.com/Sagarsen2003/dice-rolling-game) | [Pig Dice Game.code-workspace](Workspaces/Pig%20Dice%20Game.code-workspace) |
| [Dice Game](https://github.com/Sagarsen2003/Dice-Game) | [Dice Game.code-workspace](Workspaces/Dice%20Game.code-workspace) |
| [Guess My Number](https://github.com/Sagarsen2003/Guess-my-Number) | [Guess My Number.code-workspace](Workspaces/Guess%20My%20Number.code-workspace) |
| [Rock Paper Scissors](https://github.com/Sagarsen2003/Rock-Paper-Scissor-game) | [Rock Paper Scissors.code-workspace](Workspaces/Rock%20Paper%20Scissors.code-workspace) |
