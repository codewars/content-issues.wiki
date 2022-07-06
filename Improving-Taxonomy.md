## Background

The kata library is difficult to browse because it's huge (9.3K+ kata!) and lacks structure.
We'd like to improve the browsing experience by providing convenient ways to access interesting topics, and allowing users to drill down from broader concepts based on their interest.

The current tag system allows users to find kata based on keywords, but it's difficult to use because the list is large and unstructured. We also need to improve tagging in general.

Things to keep in mind:

- We need to have a good balance between breadth and depth in the taxonomy for good user experience. Too many initial items like the current tags will overwhelm users. Reducing it too much and nesting too deep will be annoying to use.
- We also don't want this metadata to be a spoiler, especially for more difficult kata. Figuring out what can be applied is often the most important.

## Implementation

The initial implementation will use the existing tag system, and introduce (internal) "tag types" to categorize them to utilize the subsets separately. This allows incremental adaption with minimal change to how search works.

Example tag types:

- `keyword`: General keywords related to the kata ("normal" tag, default)
- `topic`: Tags with wider scope than `keyword` tags (e.g., `data-structures`, `math`). May have child tags that apply this `topic` implicitly.
- `style`: Tags describing kata style (e.g., `debugging`, `refactoring`, `restricted`, `puzzles`)
- `domain`: Similar to `topic`, but specifically for career paths/domain (e.g., `backend`, `frontend`, `data-science`)
- `tool`: Tags for libraries, frameworks, packages, etc. (e.g., `numpy`, `flask`, `react`) (Couldn't think of a better type name.)

These tag types allow using subsets of tags to provide more focused navigation.

Example of making some `topic`s more accessible:

<img alt="by-topic" src="https://user-images.githubusercontent.com/639336/177463842-026b7667-0b0d-4307-8024-d872be2a1655.png" width="1000" />

## TODO

- Improve tagging (HELP WANTED)
- Improve tags: deduplicate, rename, document (HELP WANTED)
- Add navigation based on topics similar to the above example

## Current Tags

> Feel free to propose changes. We've been discussing tags in https://discord.com/channels/846624424199061524/981303825472315412

- Algorithms (topic)
- Data Structures (topic)
  - Binary Search Trees
  - Binary Trees
  - Heaps
  - Linked Lists
  - Lists
  - Monads
  - Priority Queues
  - Queues
  - Sets
  - Stacks
  - Trees
- Design Patterns (topic)
  - Singleton
  - Decorator
- Mathematics (topic)
  - Algebra
  - Geometry
  - Linear Algebra
  - Number Theory
  - Probability
  - Statistics
- Discrete Mathematics (topic)
  - Permutations
  - Combinatorics
- Language Features (topic)
- Basic Language Features (topic)
- Advanced Language Features (topic)
- Theorem Proving (topic)
- Cryptography (topic)
  - Ciphers
- Object-oriented Programming (topic)
- Functional Programming (topic)
- Logic Programming (topic)
- Reactive Programming (topic)
- Graphics (topic)
  - Image Processing
- Fundamentals
- Concurrency
- Threads
- Asynchronous
- State Machines
- Cellular Automata
- Computational Science
- Domain Specific Languages
- Regular Expressions
- Dynamic Programming
- Memoization
- Binary
- Bits
- Strings
- Arrays
- Date Time
- Big Integers
- Graph Theory
- Vectors
- Matrix
- Iterators
- Closures
- Macros
- Metaprogramming
- Reflection
- Memoization
- Search
- Compilers
- Interpreters
- Parsers
- Sorting
- Filtering
- Simulation
- Formatting
- Validation
- Recursion
- Physics
- Scheduling
- Networks
- Numerical Analysis
- Machine Learning (topic)
- Genetic Algorithms
- Randomized Algorithms
- Neural Networks
- Artificial Intelligence
- Deep Learning
- Reverse Engineering
- Event Handling
- Esoteric Languages
- Polymorphism
- Inheritance
- Games
- Riddles
- Game Solvers
- Optimization
- Performance
- Promises
- Logic
- Set Theory
- Databases
- JSON
- ASCII Art
- Unicode
- Streams
- Data Visualization
- Graphs: charts
- Web Scraping

#### Styles

- Bugs (rename to Debugging?)
- Refactoring
- Tutorials
- Puzzles
- Restricted

#### Domains

- Data Science (domain)
  - Data Frames
- Web3 (domain)
- Backend (domain)
- Frontend (domain)
  - React (tool)
  - Angular (tool)
- Security (domain)

#### Tools

- Express
- Flask
- MongoDB
- NoSQL
- NumPy
- RxJS
- SQL

