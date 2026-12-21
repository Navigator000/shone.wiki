When writing a pull request, ensure it follows this format:

**[TITLE]**  <--- Give a clear, generalized overview of what your PR does (e.g., "feat: add minimal tab completion" or "fix: prevent memory leak in parser").

**[BODY]** <--- Be specific and explain how your PR works:
- Which issue it resolves (include "Closes #<issue-number>" so GitHub links and closes it automatically; optional if not tied to an issue).
- How the new feature or fix works under the hood.
- Any edge cases or testing done.
-----

**Quick Reminders Before Submitting**
- Make sure your code passes the existing CI checks and follows .clang-format.
- Keep new features modular (include/shone.h + src/<feature>.c) as outlined in the issue guidelines.