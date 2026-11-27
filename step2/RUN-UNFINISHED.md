# Run 53e7f667: unfinished, not analysed

Started 2026-11-03 07:07 UTC, stopped 2026-11-03 10:31 UTC (parallel calls burned the shared 5-hour subscription window
from 13% to 70% in about ten minutes; the operator then held the run). Under PREREG r11 a run not resolved 7 days after
its first task call is closed as **unfinished** and reported with all its cells; analyse.py is not run.

- Cells: 40 tasks x 4 arms = 160; 64 valid, 2 invalid, 94 never reached; 35 tasks touched, 1 with all four arms valid.
- `run-cells.tsv`: every request and response line with task, arm, probe and class. Raw replies and error traces stay
  private (they contain local paths).
- Lesson: the design capped time and tasks but not the burn rate. A rerun, if any, is sequential with a daily call budget
  and a new run id.
