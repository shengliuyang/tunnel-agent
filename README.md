# GraphRAG: AI-Agent Framework for Engineering Question Answering

## Overview

This repository presents the experimental results and AI-agent implementation framework from our research paper on GraphRAG (Graph-based Retrieval-Augmented Generation) for engineering question answering. The project focuses on two key engineering disciplines: **Exploration** and **Construction**, demonstrating the effectiveness of our proposed framework compared to traditional methods.

## Project Structure

![Project Structure](pic/structure.png)

The project is organized as follows:
- **`results/`**: Contains detailed experimental results for both disciplines
  - **`kancha/`**: Exploration discipline results (勘察)
  - **`sheji/`**: Construction discipline results (施工)
- **`pic/`**: Visualization files
  - **`structure.png`**: AI-agent implementation framework diagram
  - **`score.png`**: Comparative performance scores across different models

## AI-Agent Implementation Framework

![AI-Agent Framework](pic/structure.png)

Our GraphRAG framework implements a sophisticated AI-agent system that combines graph-based knowledge representation with retrieval-augmented generation. The framework consists of:

1. **Knowledge Graph Construction**: Building domain-specific knowledge graphs from engineering standards and regulations
2. **Query Processing**: Intelligent parsing and understanding of engineering questions
3. **Graph-based Retrieval**: Leveraging graph structure for contextually relevant information retrieval
4. **Answer Generation**: Synthesizing accurate and comprehensive responses using retrieved knowledge
5. **Quality Assurance**: Multi-stage validation and verification of generated answers

## Experimental Results

### Performance Comparison

![Model Performance Scores](pic/score.png)

The experimental results demonstrate the superior performance of our GraphRAG framework compared to traditional methods:

- **GraphRAG**: Our proposed framework showing the highest accuracy
- **RAG**: Traditional Retrieval-Augmented Generation
- **GPT-4o**: Direct large language model approach

### Detailed Results

#### Exploration Discipline (勘察)

The `results/kancha/` folder contains comprehensive results for exploration-related questions, including:

- **`question.txt`**: Original questions covering geological exploration, tunnel surveying, and geological forecasting
- **`answers.txt`**: Standard reference answers
- **`graphrag.txt`**: GraphRAG model responses
- **`rag.txt`**: Traditional RAG model responses  
- **`gpt-4o.txt`**: GPT-4o direct responses

Key topics covered:
- Geological survey methods and procedures
- Tunnel advance geological prediction
- Geological complexity assessment
- Special geological condition handling
- Engineering geological investigation standards

#### Construction Discipline (施工)

The `results/sheji/` folder contains detailed results for construction-related questions, including:

- **`question.txt`**: Original questions covering tunnel construction, structural design, and construction management
- **`answers.txt`**: Standard reference answers
- **`graphrag.txt`**: GraphRAG model responses
- **`rag.txt`**: Traditional RAG model responses
- **`gpt-4o.txt`**: GPT-4o direct responses

Key topics covered:
- Tunnel structural design and construction
- Waterproofing and drainage systems
- Special geological condition construction
- Construction safety and quality control
- Material selection and structural requirements

## Key Findings

1. **Superior Accuracy**: GraphRAG consistently outperforms traditional RAG and direct LLM approaches
2. **Domain Expertise**: The framework demonstrates deep understanding of engineering standards and regulations
3. **Contextual Understanding**: Graph-based retrieval provides more relevant and accurate context
4. **Comprehensive Coverage**: Successfully handles complex engineering scenarios across multiple disciplines

## Technical Implementation

The GraphRAG framework incorporates:

- **Knowledge Graph Construction**: Automated extraction and structuring of engineering knowledge
- **Graph Neural Networks**: For learning complex relationships in engineering domains
- **Multi-hop Reasoning**: Enabling sophisticated logical inference
- **Quality Control Mechanisms**: Ensuring answer accuracy and reliability

## Usage

To explore the experimental results:

1. Navigate to the `results/` directory
2. Choose the discipline of interest (`kancha/` or `sheji/`)
3. Compare different model outputs:
   - `question.txt`: Original questions
   - `answers.txt`: Reference answers
   - `graphrag.txt`: Our proposed method
   - `rag.txt`: Traditional RAG baseline
   - `gpt-4o.txt`: Direct LLM baseline

## Citation

If you use this work in your research, please cite our paper:

```bibtex
@article{graphrag2025,
  title={GraphRAG: Graph-based Retrieval-Augmented Generation for Engineering Question Answering},
  author={Huaiyuan Sun, Liuyang Sheng},
  journal={Journal Name},
  year={2025}
}
```

## Contact

For questions or collaboration opportunities, please contact [2252056@tongji.edu.cn]

## License

This project is licensed under the MIT License - see the LICENSE file for details.
