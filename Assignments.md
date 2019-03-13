# Secure-C Tasks and Assignments

## Tasks
1. Basic language features
   1. Nullability
      * Firm up the design
      * Review design for usability and completeness
      * Adversarial review to identify holes and corner cases
      * Implement
   1. Value range
      * Firm up the design
      * Review design for usability and completeness
      * Adversarial review to identify holes and corner cases
      * Implement
   1. Integer overflow
      * Implement insertion of runtime checks where needed
   1. Safe-arrays
      * Firm up the design
      * Review design for usability and completeness
      * Adversarial review to identify holes and corner cases
      * Implement
   1. Mixed-mode support for incremental conversion to safe-C
      * Design of safe/unsafe regions and how they interact w/ one another
      * Implement
2. Library features
   1. Container and data structures
      * Study existing solutions and choose a good option
      * Enhance chosen library with our nullability, value-range, safe-arrays, and requires features
      * Identify any components that may be improved with language features
   1. Memory management 
      * Simple malloc/free wrappers
      * Memory pools
      * Reference counting
        - Manual reference counting (developer inserts obtain/release)
        - Automatic reference counting (compiler inserts obtain/release)
      * Garbage collecting
      * Ownership (like Rust)
      * For each of these
        - Identify the risks/rewards and present arguments to the team on whether or not it should be included
        - Identify any features that may be improved by language/compiler features
   1. Concurrency
      * Coroutines/channels (like Go)
      * Task/dispatcher (like GCD)
      * Monitors
      * Actors
      * For each of these
        - Identify the risks/rewards and present arguments to the team on whether or not it should be included
        - Identify any features that may be improved by language/compiler features
3. Other safety checks that require no language extension (but can be static or dynamic and may be controlled by flags)
   1. Identify other features in C that should be considered dangerous (e.g. pointer casting, pointer arithmetic, implicit casts, etc.)
   1. Implement checks for them in the tool (or identify flags to enable existing checks)
4. Exploratory language features
   1. assume() and assure() for expressing API specification; investigate formal verification and other uses of these type of API contracts
   1. others

## Assignments

* Peng: Design work on 1, a-d
* Brice: Design and implementation work on 1a-d
* Chris: Adversarial review on 1, a-d; 2a (containers and data structures)
* Xuejun: 2b (memory management); implementation work on 1 as needed
* Ganesha: 2c (concurrency)
* Long: 1.iv (mixed mode), 3 (safety checks)
* Sharon: 4 (exploratory language features)
