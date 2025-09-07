# Erlang SQLite3 Wrapper

## Project Overview

This is an Erlang/OTP library that provides a wrapper interface for SQLite3 databases. It enables Erlang applications to work with SQLite3 databases through a native port driver written in C. The library is designed to be cross-platform, supporting Windows and Linux systems.

### Key Features

- **Native SQLite3 Interface**: Direct integration with SQLite3 via C port driver
- **Cross-Platform Support**: Compatible with Windows and Linux systems  
- **OTP Compliance**: Follows Erlang/OTP design patterns with gen_server behavior
- **Prepared Statements**: Support for prepared SQL statements for better performance and security
- **Comprehensive API**: High-level API for common database operations (CRUD operations)
- **Type Safety**: Erlang type specifications for SQL values and operations
- **EUnit Testing**: Comprehensive test suite using EUnit framework
- **Timeout Support**: All operations support configurable timeouts
- **Transaction Support**: Support for SQL transactions and batch operations

## Architecture

### High-Level Architecture

The library uses a three-tier architecture:

1. **Erlang API Layer** (`src/sqlite3.erl`): High-level Erlang API with gen_server behavior
2. **Library Layer** (`src/sqlite3_lib.erl`): Helper functions and utilities
3. **C Port Driver** (`c_src/sqlite3_drv.c`): Native C driver that interfaces with SQLite3

### Key Components

- **sqlite3.erl**: Main module implementing gen_server behavior for database connections
- **sqlite3_lib.erl**: Utility library with helper functions for SQL operations  
- **sqlite3_drv.c**: C port driver handling low-level SQLite3 operations
- **sqlite3.hrl**: Header file with type definitions and debugging macros

### Port Driver Communication

The C port driver communicates with Erlang using binary protocols with defined command constants:
- `CMD_SQL_EXEC`: Execute SQL statements
- `CMD_PREPARE`: Prepare SQL statements  
- `CMD_PREPARED_BIND`: Bind parameters to prepared statements
- `CMD_PREPARED_STEP`: Execute prepared statements
- `CMD_SQL_EXEC_SCRIPT`: Execute SQL scripts

## Directory Structure

```
├── src/                    # Erlang source files
│   ├── sqlite3.erl        # Main API module (gen_server)
│   ├── sqlite3_lib.erl    # Helper library functions
│   └── sqlite3.app.src    # OTP application specification
├── include/               # Header files  
│   └── sqlite3.hrl       # Type definitions and macros
├── c_src/                # C source files for port driver
│   ├── sqlite3_drv.c     # Main port driver implementation
│   └── sqlite3_drv.h     # Port driver header file
├── test/                 # Test files
│   └── sqlite3_test.erl  # EUnit test suite
├── rebar.config          # Rebar build configuration
├── GNUmakefile          # GNU Make build file (Linux/Unix)
├── Makefile             # Windows Make build file  
└── test.sh              # Test runner script
```

## Key Files

### Critical Files

- **`src/sqlite3.erl`**: Core module implementing the SQLite3 interface as a gen_server
- **`c_src/sqlite3_drv.c`**: C port driver that interfaces with native SQLite3 library
- **`include/sqlite3.hrl`**: Type definitions, error types, and debugging macros
- **`rebar.config`**: Build configuration including port environment settings

### Configuration Files

- **`rebar.config`**: Main build configuration with port compilation settings
- **`rebar.debug.config`**: Debug build configuration  
- **`rebar.cross_compile.config.sample`**: Sample cross-compilation configuration
- **`GNUmakefile`**: GNU Make build system for Unix-like systems
- **`Makefile`**: Make build system for Windows

### Test Files

- **`test/sqlite3_test.erl`**: Comprehensive EUnit test suite
- **`test.sh`**: Simple test runner script

## Coding Conventions

### Erlang Conventions

- **Module Structure**: Standard OTP gen_server pattern
- **Function Naming**: Descriptive names with timeout variants (`function/N` and `function_timeout/N+1`)
- **Type Specifications**: Comprehensive Dialyzer type specs using custom types
- **Error Handling**: Consistent error tuples `{error, Code, Reason}` 
- **Documentation**: EDoc-style documentation with `@doc`, `@type` annotations

### Type System

The library defines comprehensive types in `sqlite3.hrl`:

```erlang
-type sql_value() :: number() | null | iodata() | {blob, binary()}.
-type sql_type() :: integer | text | double | real | blob | string().
-type sqlite_error() :: {error, integer(), string()} | {error, term()}.
-type sql_result() :: sql_non_query_result() | [{columns, [column_id()]} | {rows, [tuple()]} | sqlite_error()].
```

### C Conventions

- **Naming**: Snake_case for functions and variables
- **Error Handling**: SQLite3 return codes with proper error propagation
- **Memory Management**: Careful allocation/deallocation of SQLite3 resources
- **Thread Safety**: Async operation support with proper synchronization

### Debugging Support

Conditional compilation macros for debugging:
```erlang
-ifdef(DEBUG).
-define(dbg(Message), ?debugMsg(Message)).
-define(dbgF(Format, Data), ?debugFmt(Format, Data)).
-endif.
```

## Dependencies

### Core Dependencies

- **SQLite3**: Native SQLite3 library (3.6.1 minimum required)
- **Erlang/OTP**: Kernel and stdlib applications
- **ERL Interface**: Erlang C interface library for port driver

### Build Dependencies

- **Rebar**: Erlang build tool (included in repository)
- **C Compiler**: GCC (Linux) or Visual C++ (Windows) 
- **Make**: GNU Make (Linux) or NMake (Windows)

### Development Dependencies

- **EUnit**: Testing framework (part of OTP)
- **Dialyzer**: Static analysis tool (optional)

## Development Workflow

### Building the Project

**Linux/Unix:**
```bash
make                    # Build with dependencies
make compile           # Compile only
make debug             # Build debug version
```

**Windows:**
```bash
nmake                  # Build with Visual C++
```

**Cross-compilation:**
```bash
make cross_compile     # Build for embedded systems
```

### Running Tests

**Linux/Unix:**
```bash
make test              # Run all tests
./test.sh              # Alternative test runner
```

**Windows:**
```bash
nmake tests            # Run all tests
```

### Other Commands

```bash
make clean             # Clean build artifacts
make docs              # Generate documentation  
make static            # Run static analysis with Dialyzer
make valgrind          # Run tests under Valgrind
```

## Common Tasks

### Adding New SQL Operations

1. Define function signatures in `src/sqlite3.erl` exports
2. Implement the function with timeout support
3. Add corresponding C command in `c_src/sqlite3_drv.h` 
4. Implement C handler in `c_src/sqlite3_drv.c`
5. Add comprehensive tests in `test/sqlite3_test.erl`

### Example Pattern for New Operations:
```erlang
%% In sqlite3.erl
my_operation(Db, Param) ->
    my_operation_timeout(Db, Param, ?DEFAULT_TIMEOUT).

my_operation_timeout(Db, Param, Timeout) ->
    gen_server:call(Db, {my_operation, Param}, Timeout).
```

### Modifying Type Definitions

1. Update types in `include/sqlite3.hrl`
2. Update export_types in `src/sqlite3.erl`
3. Run Dialyzer to check type consistency
4. Update tests to cover new types

### Platform-Specific Modifications

**Windows-specific changes:**
- Update `rebar.config` port_envs for Windows
- Modify `Makefile` for Windows build
- Test with `build_port_win.bat`

**Linux-specific changes:**
- Update `GNUmakefile` 
- Modify `rebar.config` for non-Windows environments

## Important Context

### Memory Management

- The C port driver carefully manages SQLite3 prepared statements
- Prepared statements must be finalized to avoid memory leaks
- The driver maintains a list of prepared statements per connection

### Cross-Platform Considerations

- **DLL Search Path**: On Windows, `sqlite3.dll` must be in PATH or working directory
- **Compiler Differences**: Different CFLAGS for MSVC vs GCC
- **Build Systems**: Separate Makefiles for Windows (nmake) vs Unix (make)

### Error Handling Patterns

- SQLite3 errors are propagated as `{error, ErrorCode, ErrorMessage}` tuples
- Port driver errors use atom-based error indicators
- Timeout errors are handled by gen_server infrastructure

### Performance Notes

- Use prepared statements for repeated queries
- Batch operations with transactions for better performance  
- Async operations available for long-running queries

### Known Limitations

- Requires SQLite3 version 3.6.1 or higher
- Custom functions are commented out in current implementation
- Windows build requires manual SQLite3 library setup

### Testing Quirks

- Tests use in-memory databases (`:memory:`) for isolation
- Some tests require specific SQLite3 features
- Valgrind testing available on Linux for memory leak detection

### Rebar Integration

The project uses a bundled rebar executable and supports:
- Dependency management
- Cross-compilation configuration
- Port driver compilation with custom CFLAGS/LDFLAGS
- EUnit integration with XML reporting