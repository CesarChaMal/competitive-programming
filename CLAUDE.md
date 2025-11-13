# CLAUDE.md - AI Assistant Guide for Competitive Programming Repository

**Last Updated**: 2025-11-13
**Repository Type**: Competitive Programming Learning & Practice
**Primary Language**: C++
**Current Branch**: `claude/claude-md-mhy09o1oox8f1bk4-01TJJ1cQiec4gCBH8saWjgTD`

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Directory Structure](#directory-structure)
3. [Development Workflows](#development-workflows)
4. [Code Conventions](#code-conventions)
5. [Adding New Solutions](#adding-new-solutions)
6. [Study Materials Organization](#study-materials-organization)
7. [Git Workflow](#git-workflow)
8. [Key Patterns & Practices](#key-patterns--practices)
9. [Testing & Debugging](#testing--debugging)
10. [Common Tasks](#common-tasks)

---

## Repository Overview

### Purpose
This repository serves dual purposes:
1. **Problem Solving Practice**: Solutions to competitive programming problems from various online judges
2. **Algorithm Learning**: Comprehensive collection of study materials, textbooks, and topic-specific resources

### Key Characteristics
- **Age**: ~11 years old with historical solutions and learning materials
- **Scale**: 6 C++ solution files (~162 lines of code) + 23 PDF study materials (~90+ MB)
- **Focus**: Foundation-building through theoretical study combined with practical implementation
- **Platform Coverage**: Multi-judge practice (Timus, CodeChef)

### Repository Statistics
```
Total Solution Files: 6 C++ files
Total Lines of Code: 162 lines
Study Materials: 23 PDFs (9 full textbooks + 14 topic guides)
Materials Size: ~90+ MB
Active Platforms: 2 (Timus Online Judge, CodeChef)
```

---

## Directory Structure

```
/home/user/competitive-programming/
├── .git/                      # Git version control
├── .gitignore                 # Git ignore rules (*.exe, *.o, *.txt)
│
├── Timus/                     # Timus Online Judge Solutions
│   ├── 1000.cpp              # Problem 1000 (A+B problem)
│   ├── 1001.cpp              # Problem 1001 (Reverse root)
│   └── 1002.cpp              # Problem 1002 (Incomplete)
│
├── CodeChef/                  # CodeChef Contest Solutions
│   └── FEB15/                # February 2015 Contest
│       ├── CHEFEQ.cpp        # Chef and Equality problem
│       ├── CHEFCH.cpp        # Chef and Character problem
│       └── RANKLIST.cpp      # Ranklist problem (Incomplete)
│
└── Materials/                 # Study Materials & Resources
    ├── README.md             # Index of all materials
    │
    ├── [9 Full Textbooks]    # ~87 MB of algorithm books
    │   ├── Introduction to Algorithms.pdf (CLRS)
    │   ├── Introduction to Algorithms by Udi Manber.pdf
    │   ├── The Algorithm Design Manual by Steven S. Skiena.pdf
    │   ├── Algorithms 4th Edition by Sedgewick and Wayne.pdf
    │   ├── Algorithm Design by Kleinberg and Tardos.pdf
    │   ├── Algorithms by Vazirani and Dasgupta.pdf
    │   ├── Elementary Algorithms.pdf
    │   └── The C++ Programming Language by Stroustrup.pdf
    │
    ├── backtracking/         # Backtracking algorithms (3 PDFs, 1.0 MB)
    │   ├── bt1.pdf
    │   ├── bt2.pdf
    │   └── bt3.pdf
    │
    ├── dp/                   # Dynamic Programming (3 PDFs, 862 KB)
    │   ├── dp1.pdf
    │   ├── dp2.pdf
    │   └── dp3.pdf
    │
    ├── graph/                # Graph Algorithms (5 PDFs, 2.1 MB)
    │   ├── graph_part1.pdf
    │   ├── graph_part2.pdf
    │   ├── graph_part3.pdf
    │   ├── graph_part4.pdf
    │   └── graph_part5.pdf
    │
    ├── stl/                  # C++ STL (3 PDFs, 1.1 MB)
    │   ├── stl_part1.pdf
    │   ├── stl_part2.pdf
    │   └── stl_part3.pdf
    │
    └── io/                   # I/O Optimization (1 PDF, 105 KB)
        └── input_output.pdf
```

### Directory Purposes

| Directory | Purpose | Organization Method |
|-----------|---------|-------------------|
| `Timus/` | Timus Online Judge solutions | By problem number (NNNN.cpp) |
| `CodeChef/` | CodeChef contest solutions | By contest date, then problem code |
| `Materials/` | Learning resources | By topic + full textbook collection |

---

## Development Workflows

### Workflow 1: Adding a New Problem Solution

```bash
# 1. Identify the platform and problem
Platform: Timus, CodeChef, etc.
Problem: Number/Code

# 2. Create solution file in appropriate directory
# For Timus:
Timus/[problem_number].cpp

# For CodeChef:
CodeChef/[CONTEST_CODE]/[PROBLEM_CODE].cpp

# 3. Implement solution following code conventions (see below)

# 4. Test locally with sample inputs
# Create input.txt (ignored by git)
# Run: ./solution < input.txt

# 5. Commit with descriptive message
git add [file]
git commit -m "[problem_code/number] - brief description"
```

### Workflow 2: Adding Study Materials

```bash
# 1. Identify topic category
Topics: backtracking, dp, graph, stl, io, or root for full books

# 2. Place PDF in appropriate directory
Materials/[topic]/[descriptive_name].pdf

# 3. Update Materials/README.md
# Add entry under appropriate section with relative path

# 4. Commit with descriptive message
git add Materials/
git commit -m "added [material name]"
```

### Workflow 3: Starting a Contest

```bash
# 1. Create contest directory
mkdir -p CodeChef/[CONTEST_CODE]
# or Timus/ (if starting Timus problems)

# 2. During contest, create solution files as you solve
# Use problem codes as filenames

# 3. After contest, commit all solutions
git add CodeChef/[CONTEST_CODE]/
git commit -m "[contest_code] contest solutions"
```

---

## Code Conventions

### File Naming Conventions

**Timus Solutions:**
```
Format: [problem_number].cpp
Examples: 1000.cpp, 1001.cpp, 1002.cpp
```

**CodeChef Solutions:**
```
Format: [PROBLEM_CODE].cpp (uppercase)
Examples: CHEFEQ.cpp, CHEFCH.cpp, RANKLIST.cpp
Location: CodeChef/[CONTEST_CODE]/[PROBLEM_CODE].cpp
```

### C++ Code Style

**Standard Headers (Use as needed):**
```cpp
#include <iostream>     // Standard I/O
#include <iomanip>      // Output formatting (setprecision, setw)
#include <algorithm>    // sort, reverse, binary_search, etc.
#include <cmath>        // Mathematical functions
#include <map>          // Ordered map (use for frequency counting)
#include <unordered_map> // Hash map (faster lookups)
#include <vector>       // Dynamic arrays
#include <set>          // Ordered set
#include <string>       // String manipulation
```

**Typical Solution Structure:**
```cpp
#include <iostream>
#include <vector>
// ... other headers as needed
using namespace std;

int main() {
    // 1. Read number of test cases (if applicable)
    int T;
    cin >> T;

    while(T--) {
        // 2. Read problem input

        // 3. Process/solve

        // 4. Output result
        cout << result << "\n";  // Use "\n" instead of endl for speed
    }

    return 0;
}
```

**Variable Naming:**
```cpp
// Preferred style: camelCase
int testCases, numberOfElements;
long long sumOfElements;
vector<int> arr;
map<int, int> mymap;

// Acceptable: single letters for short scope
for(int i=0; i<n; ++i)  // loop counter
int T, N, A;            // standard CP variables
```

**Performance Tips (Competitive Programming):**
```cpp
// Fast I/O (add when time limits are tight)
ios_base::sync_with_stdio(false);
cin.tie(NULL);

// Use "\n" instead of endl (endl flushes buffer, slower)
cout << result << "\n";

// Pre-increment (++i) preferred over post-increment (i++)
for(int i=0; i<n; ++i)

// Use long long when dealing with large numbers
long long A, sum;

// Reserve vector capacity when size is known
vector<int> arr;
arr.reserve(N);
```

---

## Adding New Solutions

### Step-by-Step Guide

#### For Timus Problems:

```bash
# 1. Read problem at http://acm.timus.ru/problem.aspx?space=1&num=XXXX
# 2. Create solution file
touch Timus/[problem_number].cpp

# 3. Implement solution
# Reference existing solutions for style: Timus/1000.cpp

# 4. Test with sample inputs
# Create input.txt (git ignored)
g++ -std=c++11 -O2 -Wall Timus/[problem_number].cpp -o solution
./solution < input.txt

# 5. Submit to Timus and verify acceptance

# 6. Commit
git add Timus/[problem_number].cpp
git commit -m "[problem_number] - problem description"
```

#### For CodeChef Problems:

```bash
# 1. Identify contest code (e.g., FEB15, MARCH20)
# 2. Create contest directory if new
mkdir -p CodeChef/[CONTEST_CODE]

# 3. Create solution file
touch CodeChef/[CONTEST_CODE]/[PROBLEM_CODE].cpp

# 4. Implement solution
# Reference: CodeChef/FEB15/CHEFEQ.cpp for style

# 5. Test locally
g++ -std=c++11 -O2 -Wall CodeChef/[CONTEST_CODE]/[PROBLEM_CODE].cpp -o solution
./solution < input.txt

# 6. Submit to CodeChef and verify

# 7. Commit
git add CodeChef/[CONTEST_CODE]/
git commit -m "[problem_code] - problem description"
```

### Solution Template

Create this as a starting point for new problems:

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    int T;
    cin >> T;

    while(T--) {
        // Read input
        int N;
        cin >> N;

        // Solve problem
        int result = 0;

        // Output result
        cout << result << "\n";
    }

    return 0;
}
```

---

## Study Materials Organization

### Materials Index

Reference: `Materials/README.md`

The materials are organized by **learning progression** and **topic specificity**:

### Full Textbooks (9 books, ~87 MB)

**Foundational Algorithm Texts:**
1. **Introduction to Algorithms (CLRS)** - 4.9 MB
   - The definitive algorithms reference
   - Comprehensive coverage with mathematical rigor
   - Use for: Understanding algorithm correctness and complexity

2. **Introduction to Algorithms by Udi Manber** - 37 MB
   - Creative approach to algorithm design
   - Focus on problem-solving techniques
   - Use for: Developing intuition for algorithm design

3. **The Algorithm Design Manual by Steven S. Skiena** - 11 MB
   - Practical, applied approach
   - War stories from real implementations
   - Use for: Learning implementation strategies

4. **Algorithms 4th Edition by Sedgewick & Wayne** - 13 MB
   - Java-focused but algorithm-heavy
   - Visual explanations and implementations
   - Use for: Understanding algorithm visualizations

5. **Algorithm Design by Kleinberg & Tardos** - 5.0 MB
   - Focus on design patterns and paradigms
   - Excellent for greedy, DP, network flow
   - Use for: Learning algorithm design principles

6. **Algorithms by Vazirani & Dasgupta** - 1.7 MB
   - Clear, accessible explanations
   - Good balance of theory and practice
   - Use for: Quick reference and review

7. **Elementary Algorithms** - 5.8 MB
   - Fundamental concepts
   - Good for beginners
   - Use for: Building foundations

8. **The C++ Programming Language by Stroustrup** - 11 MB
   - Definitive C++ reference by language creator
   - Use for: Language features, STL internals

### Topic-Specific Guides

| Topic | Materials | When to Use |
|-------|-----------|-------------|
| **Dynamic Programming** | dp1.pdf, dp2.pdf, dp3.pdf (862 KB) | DP problems, optimization, sequence problems |
| **Graph Algorithms** | graph_part1-5.pdf (2.1 MB) | Trees, shortest paths, MST, flows, connectivity |
| **Backtracking** | bt1.pdf, bt2.pdf, bt3.pdf (1.0 MB) | Combinatorial search, constraint satisfaction |
| **C++ STL** | stl_part1-3.pdf (1.1 MB) | Data structures, iterators, algorithms |
| **I/O Optimization** | input_output.pdf (105 KB) | Fast I/O for time-critical problems |

### Recommended Study Path

```
1. Start with: Elementary Algorithms.pdf
2. Master I/O: io/input_output.pdf
3. Learn STL: stl/stl_part1.pdf → stl_part2.pdf → stl_part3.pdf
4. Study topics as needed:
   - DP: dp1.pdf → dp2.pdf → dp3.pdf
   - Graphs: graph_part1.pdf → ... → graph_part5.pdf
   - Backtracking: bt1.pdf → bt2.pdf → bt3.pdf
5. Deep dives: CLRS, Skiena, Kleinberg & Tardos
```

### UIUC Course Reference

Materials are based on: http://web.engr.illinois.edu/~jeffe/teaching/algorithms/

---

## Git Workflow

### Branch Strategy

**Current Development Branch:**
```
claude/claude-md-mhy09o1oox8f1bk4-01TJJ1cQiec4gCBH8saWjgTD
```

**Important Branch Rules:**
- Always develop on branches starting with `claude/`
- Branch names must end with matching session ID
- Pushes to incorrect branches will fail with 403 error

### Standard Git Operations

**Initial Setup:**
```bash
# Check current branch
git branch

# Create new feature branch if needed
git checkout -b claude/feature-name-[session-id]
```

**Adding Solutions:**
```bash
# Stage files
git add [file_path]

# Commit with descriptive message
git commit -m "[problem_code] - description"

# Push to remote (with upstream tracking)
git push -u origin [branch-name]
```

**Commit Message Conventions:**
```bash
# For solution additions
git commit -m "1000 - A+B problem solution"
git commit -m "CHEFEQ - Chef and equality problem"

# For material additions
git commit -m "added skiena textbook"
git commit -m "added dp part 3 tutorial"

# For updates
git commit -m "name change udi manber"
git commit -m "new illinois textbook"
```

### Git Ignore Rules

The following files are automatically ignored:
```
*.exe    # Compiled executables
*.o      # Object files
*.txt    # Text files (used for test inputs/outputs)
```

**Testing Workflow:**
```bash
# Create test input (git ignored)
echo "5 7" > input.txt

# Run solution
./solution < input.txt > output.txt

# Verify output
cat output.txt

# Clean up
rm solution input.txt output.txt
```

### Network Retry Strategy

When pushing/pulling, use exponential backoff for network failures:
```bash
# Retry logic: 2s, 4s, 8s, 16s intervals
# Up to 4 retries for network errors

git push -u origin [branch]
# If fails: wait 2s, retry
# If fails: wait 4s, retry
# If fails: wait 8s, retry
# If fails: wait 16s, retry (final attempt)
```

---

## Key Patterns & Practices

### Common Algorithm Patterns in Existing Solutions

#### Pattern 1: Frequency Counting (CHEFEQ.cpp)
```cpp
// Problem: Count frequencies and calculate operations
map<int, int> freqMap;
vector<int> frequencies;

// Count frequencies
for(int i=0; i<N; ++i) {
    cin >> value;
    freqMap[value]++;
}

// Extract frequency values
for(auto it = freqMap.begin(); it != freqMap.end(); ++it) {
    frequencies.push_back(it->second);
}

// Sort in descending order
sort(frequencies.rbegin(), frequencies.rend());

// Calculate result
int result = 0;
for(int i=1; i<frequencies.size(); ++i) {
    result += frequencies[i];
}
```

#### Pattern 2: Simple I/O (1000.cpp)
```cpp
// Problem: Basic arithmetic
int a, b;
cin >> a >> b;
cout << a + b << endl;
```

#### Pattern 3: Reverse Processing (1001.cpp)
```cpp
// Problem: Process inputs and output in reverse
vector<double> results;

while(cin >> num) {
    results.push_back(sqrt(num));
}

// Output in reverse
for(int i = results.size()-1; i >= 0; --i) {
    cout << fixed << setprecision(4) << results[i] << "\n";
}
```

#### Pattern 4: Multiple Test Cases
```cpp
int T;
cin >> T;

while(T--) {
    // Read input for this test case

    // Solve

    // Output result
    cout << result << "\n";
}
```

### Common Competitive Programming Techniques

**1. Fast I/O:**
```cpp
ios_base::sync_with_stdio(false);
cin.tie(NULL);
```

**2. Data Type Selection:**
```cpp
int      // -2^31 to 2^31-1 (~2e9)
long long // -2^63 to 2^63-1 (~9e18)
```

**3. STL Container Selection:**
```cpp
vector<int>          // Dynamic array, O(1) access
map<int, int>        // Ordered map, O(log n) operations
unordered_map<int, int> // Hash map, O(1) average operations
set<int>             // Ordered set, O(log n) operations
priority_queue<int>  // Max heap
```

**4. Common Algorithm Implementations:**
```cpp
// Sorting
sort(arr.begin(), arr.end());              // Ascending
sort(arr.rbegin(), arr.rend());           // Descending

// Binary search
binary_search(arr.begin(), arr.end(), x);  // Returns bool
lower_bound(arr.begin(), arr.end(), x);   // First >= x
upper_bound(arr.begin(), arr.end(), x);   // First > x

// Reversing
reverse(arr.begin(), arr.end());
```

---

## Testing & Debugging

### Local Testing Setup

**Compilation:**
```bash
# Standard compilation
g++ -std=c++11 -O2 -Wall solution.cpp -o solution

# With debugging symbols
g++ -std=c++11 -g -Wall solution.cpp -o solution

# With all warnings
g++ -std=c++11 -O2 -Wall -Wextra -Wshadow solution.cpp -o solution
```

**Running Tests:**
```bash
# Single test case
./solution < input.txt

# Multiple test cases
./solution < test1.txt > output1.txt
./solution < test2.txt > output2.txt

# Compare with expected output
diff output.txt expected.txt
```

### Debugging Strategies

**1. Add Debug Output (commented in submission):**
```cpp
#ifdef DEBUG
    cerr << "Debug: variable = " << variable << endl;
#endif
```

**2. Use Test Cases in Comments:**
```cpp
// See: Timus/1002.cpp for example
/*
Test Case 1:
Input:
3
1 2 3
Expected:
6
*/
```

**3. Common Bug Checks:**
```cpp
// Integer overflow - use long long
long long sum = 0;

// Array bounds - check i < n
for(int i=0; i<n; ++i)

// Division by zero
if(denominator != 0) result = numerator / denominator;

// Empty container
if(!vec.empty()) process(vec[0]);
```

### Incomplete Solutions

When a solution is incomplete (like `1002.cpp`, `RANKLIST.cpp`):
- Keep test cases and approach in comments
- Add `// TODO:` comments for missing parts
- Don't commit compilation errors
- Mark as "incomplete" in commit message

---

## Common Tasks

### Task 1: Solve a New Timus Problem

```bash
# 1. Check problem statement at http://acm.timus.ru/
# 2. Create solution file
vim Timus/1003.cpp

# 3. Write solution following conventions

# 4. Test locally
g++ -std=c++11 -O2 -Wall Timus/1003.cpp -o solution
./solution < input.txt

# 5. Submit and verify

# 6. Commit
git add Timus/1003.cpp
git commit -m "1003 - problem description"
git push -u origin [branch]
```

### Task 2: Participate in CodeChef Contest

```bash
# 1. Create contest directory
mkdir -p CodeChef/DEC25

# 2. For each problem solved, create file
vim CodeChef/DEC25/PROBLEM1.cpp
vim CodeChef/DEC25/PROBLEM2.cpp

# 3. After contest, commit all
git add CodeChef/DEC25/
git commit -m "DEC25 contest solutions"
git push -u origin [branch]
```

### Task 3: Add New Study Material

```bash
# 1. Download PDF
# 2. Place in appropriate directory
mv download.pdf Materials/dp/dp4.pdf

# 3. Update Materials/README.md
vim Materials/README.md
# Add: dp/dp4.pdf

# 4. Commit
git add Materials/
git commit -m "added dp part 4 tutorial"
git push -u origin [branch]
```

### Task 4: Review Algorithm Topic

```bash
# 1. Navigate to Materials
cd Materials/

# 2. Identify relevant PDFs
# For Dynamic Programming: dp/*.pdf
# For Graphs: graph/*.pdf
# For STL: stl/*.pdf

# 3. Open and study
# (Use PDF viewer of choice)

# 4. Practice with problems from that topic
```

### Task 5: Optimize Slow Solution

```bash
# 1. Add fast I/O
ios_base::sync_with_stdio(false);
cin.tie(NULL);

# 2. Use "\n" instead of endl

# 3. Check data types (use long long if needed)

# 4. Consider STL container efficiency
# map → unordered_map (if order not needed)
# vector push_back → reserve + push_back

# 5. Review algorithm complexity
# O(n²) → can it be O(n log n) or O(n)?
```

---

## Best Practices for AI Assistants

### When Adding Solutions:

1. **Always follow naming conventions** (problem number/code as filename)
2. **Place in correct directory** (Timus/ or CodeChef/[CONTEST]/)
3. **Include fast I/O** for time-critical problems
4. **Use appropriate data types** (long long for large numbers)
5. **Add comments** for complex logic
6. **Test before committing** (no compilation errors)
7. **Use descriptive commit messages**

### When Adding Materials:

1. **Categorize correctly** (topic subdirectory or root for full books)
2. **Update Materials/README.md** with new entries
3. **Use descriptive filenames**
4. **Commit with clear message** ("added [material name]")

### When Analyzing Code:

1. **Check Materials first** for algorithm theory
2. **Look at similar solved problems** for patterns
3. **Consider time/space complexity** (competitive programming focus)
4. **Verify I/O format** matches problem requirements
5. **Test with edge cases** (empty input, max values, etc.)

### When Refactoring:

1. **Preserve competitive programming style** (compact, efficient)
2. **Don't over-engineer** (solutions should be straightforward)
3. **Keep fast I/O optimizations**
4. **Maintain compatibility** with online judge compilers
5. **Test thoroughly** after changes

---

## Platform-Specific Notes

### Timus Online Judge
- URL: http://acm.timus.ru/
- Problem numbering: Sequential (1000, 1001, ...)
- Judge: GNU C++ 11
- Time limits: Often tight, optimize I/O
- File naming: `[problem_number].cpp`

### CodeChef
- URL: https://www.codechef.com/
- Problem codes: Uppercase (CHEFEQ, CHEFCH, ...)
- Contests: Monthly (FEB15, MAR15, ...)
- Judge: GNU GCC with various C++ standards
- File naming: `[PROBLEM_CODE].cpp` in `CodeChef/[CONTEST]/`

---

## Quick Reference

### Essential Commands

```bash
# Compile and run
g++ -std=c++11 -O2 -Wall [file].cpp -o solution && ./solution < input.txt

# Check git status
git status

# Stage, commit, push
git add [file]
git commit -m "message"
git push -u origin [branch]

# View commit history
git log --oneline -5
```

### Key File Paths

```
Solutions Root:   /home/user/competitive-programming/
Timus:           /home/user/competitive-programming/Timus/
CodeChef:        /home/user/competitive-programming/CodeChef/
Materials Index: /home/user/competitive-programming/Materials/README.md
```

### Useful Links

- UIUC Algorithms Course: http://web.engr.illinois.edu/~jeffe/teaching/algorithms/
- Timus Online Judge: http://acm.timus.ru/
- CodeChef: https://www.codechef.com/

---

## Conclusion

This repository is a **learning-focused competitive programming environment** that balances theoretical study with practical problem-solving. The extensive materials collection (90+ MB of PDFs) indicates a strong emphasis on understanding algorithms deeply before implementation.

### Key Takeaways for AI Assistants:

1. **Respect the organization**: Solutions by platform, materials by topic
2. **Follow naming conventions**: Problem number/code as filename
3. **Prioritize efficiency**: Fast I/O, optimal data structures
4. **Test thoroughly**: Competitive programming requires correctness
5. **Commit meaningfully**: Clear messages for tracking progress
6. **Learn from materials**: Extensive resources available for reference

---

**Document Version**: 1.0
**Created**: 2025-11-13
**Repository Age**: ~11 years
**Last Commit**: 74f45ca (chefeq)
