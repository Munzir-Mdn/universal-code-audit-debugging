# Tools reference
Use project-configured tools first; examples are optional, not installation instructions. Check versions and availability. Inspect scripts before execution; even build/test commands can execute arbitrary code.

| Stack | Examples |
|---|---|
| Python | Ruff, pytest, Bandit, pip-audit |
| Java | javac, JUnit, SpotBugs |
| JS/TS | ESLint, tsc, configured test runner, npm audit |
| C/C++ | GCC, GDB, Clang-Tidy |
| PHP | php -l, PHPStan, PHPUnit |
| Web/API | Playwright, DevTools, curl, Postman |
| Database | EXPLAIN on authorized test data |
| Security | Semgrep, CodeQL, OWASP ZAP on authorized isolated targets |
| Git | git status, git diff |

External advisory lookups may need network authorization. Do not install or run tools automatically when permission is missing.
