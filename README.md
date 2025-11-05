# AlgoMind — an AI system that outperforms ChatGPT in solving unseen LeetCode medium and hard problems

## Overview

**AlgoMind** is an intelligent problem-solving system designed to simplify the process of tackling Data Structures and Algorithms (DSA) challenges.  
By leveraging advanced language models and Retrieval-Augmented Generation (RAG) techniques, AlgoMind guides users through complex coding problems, providing structured, step-by-step reasoning and executable solutions.

It transforms the often daunting task of DSA practice into an intuitive, interactive, and insightful learning experience.

### Current Approach:

Open to suggestions:

```mermaid
flowchart TD
    A[Start] --> B[Generate problem approach]
    B --> C[Generate pseudo code]
    C --> D[Generate Python code with test cases]
    D --> E[Initialize variables]
    E --> F{Tries <= 5 and\nnot solved?}
    F -->|Yes| G[Attempt to execute code]
    G --> H{Execution successful\nand all tests passed?}
    H -->|No| I[Handle Failure]
    I --> J[Update Python code]
    J --> F
    H -->|Yes| K[Mark as solved]
    K --> F
    F -->|No| L[Return results]
    L --> M[End]

    style F decision
    style H decision
```

```mermaid
flowchart TD
    A[Start handleFailure] --> C[Trying to correct the code]
    C --> D[Get code corrector prompts with test case failure and error messages]
    D --> E[Initialize LLM with OpenAI GPT-4]
    E --> F[Generate corrected code with test cases using LLM]
    F --> G[Extract and process corrected code with tests]
    G --> I[Return corrected code]
    I --> J[Return corrected code]
    J --> K[End handleFailure]
```

## Features

- **Agentic LLM Integration**: Harnesses large language models to understand, deconstruct, and solve complex DSA problems step-by-step, mirroring human logical reasoning.
- **Retrieval-Augmented Generation (RAG)**: Combines retrieval of the latest problem-solving patterns and algorithmic insights with generative reasoning to produce optimized, context-aware solutions.
- **Intelligent Code Execution Loop**: Executes and validates generated Python code with built-in test cases, iteratively refining the solution based on error messages and failed assertions until convergence.

## Challenges

- **Logical Comprehension by LLMs**: Training models to not only generate code but also truly grasp algorithmic logic and edge cases.
- **Model Dependency**: The system’s effectiveness is inherently tied to the reasoning depth and accuracy of the underlying LLM.

## Usage

1. **Input Problem Statement**  
   Provide a DSA problem statement through the command-line interface or the web-based UI.

2. **Receive Solution**  
   AlgoMind analyzes the problem using Agentic LLM reasoning and RAG-enhanced retrieval, generating an executable solution along with step-by-step explanations.

3. **Explore & Iterate**  
   Review generated code, test outputs, and explanations. Use the interactive playground to refine solutions or explore alternative approaches.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

For any questions or support, feel free to reach out.
