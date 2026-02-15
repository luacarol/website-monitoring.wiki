# Go Programming Language - Study Notes

## Introduction
- **Go** (also known as **Golang**) is a programming language
- Created by **Google** in **2009**
- Modern alternative to C and Java with faster compilation

## Why Go was Created
- Google had most of their codebase in C, but compilation was complicated
- Needed a modern language that was simpler and faster to compile
- Designed to be powerful yet simple

## Key Features
- **Fast compilation** process
- **Powerful modularization** through packages (imports)
- **Simple syntax** with only **25 keywords**
- **Convention-based** language - fast development without syntax overhead
- **Excellent concurrency support** for parallel processes

## Installation and Setup
- Official website: https://go.dev/
- Check version: `go version`

### Directory Structure Convention
Create a `go` folder in your user directory with:
- **`bin/`** - Compiled binaries
- **`pkg/`** - Imported packages  
- **`src/`** - Source code

## Development Environment
- **VS Code** recommended with Go plugin
- Commands:
  - `go run <filename.go>` - Compile and execute
  - `go build <filename.go>` - Compile to binary
  - `./<binary_name>` - Execute binary

### Important Notes
- If you change code, recompile binary to see changes
- `go run` is convenient as it compiles AND executes automatically

## Syntax Basics
- **No semicolons** required
- **Braces convention**: Opening brace `{` on same line as function
- **Unused variables not allowed** - compiler error
- **Case sensitive** language

## Data Types and Variables
### Numeric Types
- No generic `float` - use `float32` or `float64`
- Use `reflect` package to check variable types

### Variable Declaration
```go
// Explicit type
var name string = "John"

// Type inference
var name = "John"

// Short declaration (inside functions only)
name := "John"
```

## User Input
```go
// Formatted input
var command int
fmt.Scanf("%d", &command)

// Simple input
fmt.Scan(&command)
```

## Control Flow
### Conditionals
- Must use **expressions** (no bare variables)
- Example: `if condition == true { }`

### Switch Statements
- **No `break` needed** - automatic fallthrough prevention

### Loops
- **No `while` loop** in Go
- Use `for` for all iterations

## Web Communication
```go
import "net/http"

// Functions often return multiple values
response, err := http.Get(site)
if err != nil {
    fmt.Println("Error accessing site:", err)
    return
}
defer response.Body.Close() // Always close resources
```

**Testing URL**: https://httpbin.org/

## Collections
### Arrays
- Fixed-size collections of same type
- Must define size: `var arr [5]int`

### Slices
- Dynamic arrays (no fixed size)
- Built on top of arrays (abstraction)
- Capacity doubles when using `append()`

```go
var slice []int
slice = append(slice, 1, 2, 3)
```

## File Operations
```go
file, err := os.Open("filename.txt")
if err != nil {
    // handle error
}
defer file.Close() // Always close files
```

## Best Practices
1. **Use constants** for magic numbers
2. **Always close resources** (files, connections) with `defer`
3. **Handle errors** explicitly
4. **Return 0** for successful program exit: `os.Exit(0)`
5. **Follow Go conventions** for naming and structure
6. **Use short variable declarations** (`:=`) when possible
7. **Check for unused variables** before compiling

## Common Patterns
- **Multiple return values** for functions (value, error)
- **Explicit error handling** instead of exceptions
- **Defer statements** for cleanup operations
- **Package-based organization** of code

## Project Goal
**Website Monitor** - A tool to monitor website availability and status

---
*Notes: Go is designed for simplicity, reliability, and efficiency. Focus on writing clear, idiomatic Go code.*
