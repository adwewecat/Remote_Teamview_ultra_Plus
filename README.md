# Remote_Teamview_ultra_Plus (optimizerDuck)

> Windows-only elevated WPF optimization utility (`net10.0-windows`, WPF-UI 4.3.0, GPL-3.0), tích hợp từ `itsfatduck/optimizerDuck` cùng bộ quy trình `Skill_Workflow_A.I`.

## Setup & Installation

Yêu cầu **.NET 10 SDK** (`net10.0-windows`) và **Windows 10/11** (chạy với quyền Administrator khi thực thi app).

```powershell
dotnet restore optimizerDuck.slnx
```

## Running & Testing

```powershell
# Build Release (TreatWarningsAsErrors enabled)
dotnet build optimizerDuck.slnx -c Release

# Run xUnit v3 test suite
dotnet run --project optimizerDuck.Test\optimizerDuck.Test.csproj -c Release -- -longRunning 30

# Publish Portable / Single-file executable
.\publish.bat portable --no-pause
```

## Project Docs

- `GEMINI.md` — Core architecture, tech stack, commands, and workflow rules
- `PROGRESS.md` — Latest 10 development milestones and next steps
- `ARCHIVE.md` — Historical milestones rotated from `PROGRESS.md`

