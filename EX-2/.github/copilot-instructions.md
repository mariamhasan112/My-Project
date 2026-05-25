# Copilot instructions for NTierTodoApp

This repository is a small ASP.NET Core MVC n-tier sample. Follow these focused guidelines when editing code or adding features.

- **Big picture:** The app uses a simple n-tier structure: controllers in `NTierTodoApp/` (e.g. `HomeController.cs`), business logic in `NTierTodoApp/Business/TaskService.cs`, data access in `NTierTodoApp/DataAccess/TaskRepository.cs`, models in `NTierTodoApp/Models/TaskItem.cs`, and Razor views under `NTierTodoApp/Views/` (see `Views/Home/Index.cshtml`). `Program.cs` wires up MVC and DI.

- **Runtime & project:** The web project is `NTierTodoApp/NTierTodoApp.csproj`. Build and run locally with:

  ```bash
  dotnet restore
  dotnet build NTierTodoApp/NTierTodoApp.csproj -c Debug
  dotnet run --project NTierTodoApp/NTierTodoApp.csproj
  ```

- **Target framework:** The compiled output shows `net10.0` (see `bin/Debug/net10.0`). Assume this target when adding new code or package references.

- **Configuration & logging:** `NTierTodoApp/appsettings.json` holds basic logging and `AllowedHosts`. Use standard ASP.NET Core configuration patterns if you add settings.

- **Dependency injection conventions:** `Program.cs` registers `TaskRepository` as a singleton and `TaskService` as transient. The repository is an in-memory store (shared state) — expect data to persist only while the app runs. If you introduce a persistent store, update DI registrations and migration logic accordingly.

- **Controller ↔ Service ↔ Repository patterns:** Controllers (e.g. `HomeController`) receive a `TaskService` via constructor injection and call methods like `GetTasks()`, `AddTask(string)`, `CompleteTask(int)`, `DeleteTask(int)`. Implement changes in this order: View → Controller action → Service → Repository.

- **Forms & routing:** Views use Razor forms with `asp-action` pointing to controller actions (`AddTask`, `CompleteTask`, `DeleteTask`). Keep method signatures matching posted form fields (e.g., `int id`, `string title`). Routing uses the default map in `Program.cs` so add routes only if needed.

- **TODO markers & incomplete behavior:** Several files include `// TODO:` comments (for example delete-related TODOs in `TaskService.cs` and `TaskRepository.cs`). When implementing TODOs, remove the TODO comments and add unit tests if possible (no tests exist currently).

- **No external services:** Current code uses only in-memory data; there are no external DBs, queues, or third-party APIs. If adding integrations, document new appsettings keys and update DI in `Program.cs`.

- **Editing tips for agents:**
  - To change business logic, edit `NTierTodoApp/Business/TaskService.cs` and keep repository calls minimal.
  - To change storage, replace `NTierTodoApp/DataAccess/TaskRepository.cs` implementation and adjust the DI registration in `Program.cs`.
  - To add view elements, update `NTierTodoApp/Views/Home/Index.cshtml` and matching controller POST handlers.

- **Build & debug hints:** Use Visual Studio or `dotnet run` for quick runs. For iterative development use `dotnet watch run --project NTierTodoApp/NTierTodoApp.csproj` (if SDK supports watch for the target framework).

- **Files & paths to inspect when making changes:** `NTierTodoApp/Program.cs`, `NTierTodoApp/Controllers/HomeController.cs`, `NTierTodoApp/Business/TaskService.cs`, `NTierTodoApp/DataAccess/TaskRepository.cs`, `NTierTodoApp/Views/Home/Index.cshtml`, `NTierTodoApp/appsettings.json`.

If anything is unclear or you want more detail (tests, CI, or DB integration), tell me which area to expand. After your feedback I'll iterate on this document.
