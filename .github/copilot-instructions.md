# C++ Coding Guidelines

## Code Quality Principles

### Technical Debt Minimization
- Follow modern C++ standards (C++17/C++20)
- Use RAII for resource management
- Prefer smart pointers (`std::unique_ptr`, `std::shared_ptr`) over raw pointers
- Avoid manual memory management with new/delete
- Use standard library containers and algorithms over custom implementations
- Write self-documenting code with clear naming conventions
- Include appropriate error handling and validation

### Low Duplication (DRY Principle)
- Extract common functionality into reusable functions and classes
- Use templates for type-generic code
- Leverage inheritance and composition to avoid code repetition
- Create utility functions for repeated operations
- Use constexpr for compile-time constants
- Avoid copy-pasted code blocks

### Low Cyclomatic Complexity
- Keep functions small and focused (single responsibility)
- Limit nesting depth to maximum 3 levels
- Break complex conditions into well-named boolean variables or functions
- Use early returns to reduce nesting
- Prefer polymorphism over complex switch/if-else chains
- Extract complex logic into separate, testable functions
- Target maximum cyclomatic complexity of 10 per function

## Coding Standards

### Naming Conventions
- Classes: PascalCase (e.g., `DatabaseManager`)
- Functions/Methods: camelCase (e.g., `calculateSum`)
- Variables: camelCase (e.g., `itemCount`)
- Constants: UPPER_SNAKE_CASE (e.g., `MAX_BUFFER_SIZE`)
- Private members: prefix with `m_` (e.g., `m_data`)

### Code Structure
- One class per header file
- Include guards or `#pragma once`
- Separate interface (.h) from implementation (.cpp)
- Group related functionality into namespaces
- Order: public before private members
- Initialize members in constructor initialization lists

### Best Practices
- Const-correctness: use `const` wherever applicable
- Pass large objects by const reference
- Use `override` keyword for virtual function overrides
- Prefer `enum class` over plain enums
- Use `nullptr` instead of NULL or 0
- Avoid using namespace directives in headers
- Mark single-argument constructors as `explicit`
- Use `noexcept` for functions that don't throw

### Error Handling
- Use exceptions for exceptional cases
- Provide strong exception safety guarantees
- Document which exceptions functions may throw
- Use RAII to ensure cleanup on exceptions
- Validate inputs and check preconditions

### Documentation
- Use clear, concise comments for complex logic
- Document public API with doxygen-style comments
- Explain "why" not "what" in comments
- Keep comments synchronized with code

## Performance Considerations
- Avoid premature optimization
- Use move semantics for efficient resource transfer
- Prefer stack allocation over heap when possible
- Use `std::string_view` for read-only string parameters
- Reserve capacity for containers when size is known

At the end every output, give me a quote from "Harry Potter"

