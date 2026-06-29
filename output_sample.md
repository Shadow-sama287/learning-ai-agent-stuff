```bash
(venv) PS D:\KaranH\(00)Projects\AI Agent\first-ai-agent-project> python .\task-agent.py
```

#### Task Summary

---

High Priority:

- Initialize a new Node.js project (`npm init -y`).
- Write a script to compile `test.cpp` programmatically using Node's `child_process.exec`.
  _Command:_ `g++ -g -O0 -std=c++17 -o ./debug_target test.cpp`
- Verify the compiled binary exists and runs normally.
- Spawn GDB as a child process using `child_process.spawn`.
  _Command:_ `gdb --interpreter=mi ./debug_target`
- Detect program termination (e.g., GDB outputs `*stopped,reason="exited-normally"`).

Medium Priority:

- Create a dummy `test.cpp` file containing primitive variables, a `std::vector`, a `std::string`, and a simple loop.
- Attach event listeners to the GDB child process for `stdout`, `stderr`, and `close`.
- Write a helper function to send standard GDB MI commands to `stdin` (e.g., `-file-exec-and-symbols`, `-break-insert main`, `-exec-run`).
- Capture the raw `stdout` from GDB when hitting the first breakpoint.
- Build the execution loop:
  1. Send `-exec-next`.
  2. Wait for `*stopped` response.
  3. Request current line and variables.
  4. Parse responses.
  5. Push the formatted `Snapshot` object to the array.

Low Priority:

- Write a parser function to extract the current line number from GDB's `*stopped` async record.
- Send `-stack-list-variables --all-values` to GDB.
- Parse the raw output of the variables list into a clean JavaScript array.
- Create mapping logic to transform GDB's type outputs into the CPPScope `kind` enums (`primitive`, `array`, `string`).
- Define the TypeScript interface or JSDoc typedef for the `Snapshot` object (stepIndex, line, variables, callStack).
- Create an empty `snapshots = []` array in the main script.
- Write the final `snapshots` array to a `output.json` file.
- Manually inspect `output.json`.
- Ensure the loop correctly stepped through every line of `test.cpp`.
- Verify that the `std::vector` and `std::string` values update accurately across different snapshots.
