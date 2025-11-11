
```mermaid
%{{
  "theme": "base",
  "themeVariables": {
    "primaryColor": "#ffffff",
    "primaryTextColor": "#000000",
    "primaryBorderColor": "#000000",
    "lineColor": "#000000",
    "secondaryColor": "#ffffff",
    "tertiaryColor": "#ffffff",
    "fontSize": "14px",
    "noteBkgColor": "#ffffff",
    "noteTextColor": "#000000"
  }
}}%

sequenceDiagram
    participant MainThread
    participant ProducerThread
    participant Consumer
    participant ReblockOOCInstruction
    participant UnaryOOCInstruction

    MainThread->>ReblockOOCInstruction: processInstruction()
    ReblockOOCInstruction->>ProducerThread: start readBinaryBlock()

    Note over ProducerThread,MainThread: Main Thread calls task.get() and waits...

    ProducerThread->>ProducerThread: Reads all blocks from file...
    ProducerThread-->>ReblockOOCInstruction: finishes reading
    ReblockOOCInstruction-->>MainThread: returns control

    MainThread->>UnaryOOCInstruction: processInstruction()
    UnaryOOCInstruction-->>MainThread: getStreamHandle() finds populated queue

    Note right of MainThread: The while loop now executes correctly.

```