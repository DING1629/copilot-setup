---
applyTo: "**/*Test*.cs, **/*Spec*.cs"
---
# C# 単体テスト規範（省 Token 降噪版）

1. **跟隨既有框架**：先確認當前測試專案使用的框架（xUnit / NUnit / MSTest）與 Mock 套件（Moq / NSubstitute），嚴禁引入新套件或變更既有測試結構。
2. **保護既有測試**：既有測試失敗時先分析根因，未經確認禁止刪除、跳過（`Skip`/`Ignore`）或弱化既有 Assert。
3. **日語測試說明**：測試案例註解、DisplayName 或 Arrange/Act/Assert 說明跟隨專案風格使用**日語**。
4. **最小範圍執行指令**（避免輸出幾百行無關 Log 塞爆 Context）：
   ```powershell
   dotnet test <TestProject.csproj> --no-restore --nologo --verbosity minimal --filter "FullyQualifiedName~<ClassName.MethodName>"
   ```
   若已編譯過，可加上 `--no-build` 進一步加速。
