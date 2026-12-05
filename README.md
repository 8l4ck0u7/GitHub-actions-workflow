# Continous Integration

workflow uruchamia się podczas git push na branch'u lab08-workflow

Lista kontroli:
- struktura repo (Repository check passed.)
- przywrocenie zależności (  Determining projects to restore...)
- budowanie projektu (Build succeeded.)
- publikowanie proejktu ( Lab04 -> /home/runner/work/GitHub-actions-workflow/GitHub-actions-workflow/artifacts/app/)
- wgrywanie artefaktów (Artifact download URL:)
- uruchomienie projektu (Hello, World!)

podczas sprawdzania struktury repo  sprawdzana jest wersja .NET oraz PROEJCT_PATH

 env:
    DOTNET_VERSION: 10.0.x
    PROJECT_PATH: (path)
    DOTNET_ROOT: (path)
Repository check passed.
Project: (path)
README.md is present and not empty.

Logi można znaleźć w:
Github > Actions > All workflows > najnwoszy worflow

artefakty:
Github > Actions > All workflows > najnwoszy worflow > build > upload build artifact > artifact download URL

Paczkę artifdact będzie pod nazwą app-(sha) i będa przechowywane przez 7 dni
