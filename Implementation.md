# Process

For each annotation, we have to complete the following steps:
1. Define the annotation
   * Syntax and semantics
   * Design documentation with explanation and examples
2. Handle the annotations
   * Parse and recognize the annotation
   * Perform basic checks on the parameters (ex. type)
   * Attach the parameter to the appropriate AST node
3. Check annotations
   * Type-checking based on annotations
     - Check assignments and arguments to function calls
4. Propagate annotations
   * Propagate annotation metadata through a function according to the code
   * Update the annotation metadata based on the code
5. Use annotations
   * Utilize the information in the annotation to check the desired feature
     - Check pointer dereferences with nullability
     - Check buffer accesses with specified lengths
     - Check loop conditions with value ranges
     - Check for arithmetic overflow / divide by zero with value ranges
6. Infer annotations
   * Analyze legacy code to determine valid annotations for the code
   * Insert annotations into the code automatically
7. Evaluate checkers
   * Validate functionality
   * Validate guarantees (can this checker guarantee 100% recall / no false negatives)
   * Validate usability (is it easy to use, how is the false positive rate)
   * Validate performance impact