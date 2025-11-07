# OPERATING-MODES-OF-ARM-CORTEX-M3

graph TD
    subgraph Processor State
        A[Thread Mode <br> Privileged or Unprivileged]
        B[Handler Mode <br> Always Privileged]
    end

    A -- Exception Occurs --> B
    B -- Exception Return --> A

    C[Reset] --> A
    D[Supervisor Call (SVC)] -- from Thread Mode --> B
