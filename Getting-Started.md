# Getting Started

## Requirements

| Requirement | Details |
|---|---|
| Operating system | Windows (the program calls the `powershell` executable) |
| Go | 1.26.5 or newer (as declared in `go.mod`) |
| LM Studio | Local server running, with at least one model loaded |

`powershell` must be available on your `PATH`. This is the case on a standard Windows installation.

## 1. Prepare LM Studio

1. Open LM Studio and load a model.
2. Start the local server.
3. Set the server port to **1235**.

General ARM expects the API at `http://localhost:1235`. LM Studio's default port is `1234`, so you must either change the port in LM Studio or edit the endpoints in the source (see [Configuration](Configuration)).

## 2. Get the code

```bash
git clone https://github.com/ARM-technology/General_ARM.git
cd General_ARM
```

## 3. Build or run

Build an executable:

```bash
go build -o general-arm.exe .
```

Or run without building:

```bash
go run .
```

## 4. First run

1. Start the program. The main menu appears.
2. Choose **`1`** to list the loaded models and select one.
3. Choose **`3`** to start the AI agent and type a goal, for example:

   ```
   You > Show me the 5 processes using the most memory
   ```

Continue to [Usage](Usage) for details on every menu option.