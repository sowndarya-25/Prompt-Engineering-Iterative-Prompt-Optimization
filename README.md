# Prompt Engineering: Iterative Prompt Optimization

## 1. Project Overview

This project demonstrates how prompt engineering techniques can improve the quality, consistency and reliability of AI-generated responses.

A customer support message classification task is selected to experiment with different prompt structures. Four prompt versions are developed, tested and compared using a fixed set of customer messages.

The experiment focuses on understanding how changes in instructions, classification rules and output formatting influence AI-generated results.

## 2. Project Objective

The main objectives of this project are:

- Understand the fundamentals of prompt engineering.
- Develop multiple versions of a prompt for the same task.
- Improve prompts through iterative modifications.
- Evaluate AI-generated outputs using fixed test inputs.
- Compare different prompt versions.
- Identify the changes that contribute most to output quality.

## 3. Selected Task

**Customer Support Message Classification**

The objective is to analyze customer support messages and extract the following information:

1. Category – Billing, Delivery, Technical Support or General Inquiry.
2. Priority – High, Medium or Low.
3. Sentiment – Positive, Negative or Neutral.
4. Summary – A brief description of the customer's issue.
5. Suggested Response – A suitable professional response.

## 4. Tools Used

- ChatGPT – Generating and testing AI responses.
- Prompt Engineering – Designing and optimizing prompts.
- Visual Studio Code – Creating and organizing project files.
- Markdown – Documenting prompts and results.
- GitHub – Project version control and submission.

## 5. Prompt Optimization Approach

Four prompt versions are developed progressively.

| Version | Technique | Main Focus |
|---|---|---|
| V1 | Basic Prompt | Simple task instructions |
| V2 | Detailed Prompt | Explicit classification rules |
| V3 | Structured Prompt | Consistent JSON output |
| V4 | Optimized Prompt | Ambiguity handling and reliability |

## 6. Testing Methodology

Three fixed customer support messages are selected as test inputs.

Every prompt version is tested against the same three messages.

This ensures that the comparison is based on identical inputs rather than different testing conditions.

A total of 12 prompt executions are performed.

## 7. Evaluation Criteria

The generated outputs are evaluated using the following criteria:

- Classification correctness.
- Priority identification.
- Sentiment detection.
- Output consistency.
- Handling of ambiguous information.
- Quality of suggested responses.

## 8. Project Structure

The repository contains separate folders for prompt versions, test inputs, generated outputs and improvement analysis.

## Final Project Results

Four prompt versions were developed and evaluated using three fixed customer support test cases.

The final optimized prompt (V4) achieved the following results:

- Category Classification: 3/3 correct
- Priority Classification: 3/3 correct
- Sentiment Analysis: 3/3 correct
- Total Classification Decisions: 9/9 correct

The experiment demonstrated improvements in classification consistency, sentiment interpretation, response quality, and output structure.

Prompt V4 was selected as the final optimized version based on its performance across the three test cases.

**Note:** These results are limited to the test cases used in this experiment.

## 9. Conclusion

This experiment demonstrates the importance of iterative prompt engineering.

By progressively improving instructions, classification rules and output constraints, the project investigates how prompt design influences the quality and consistency of AI-generated responses.