# Prompt Optimization – Comparative Analysis

## 1. Introduction

The objective of this project was to improve a customer support classification prompt through multiple iterations.

Four prompt versions were developed and tested using the same three customer messages. Each version introduced specific improvements to classification instructions, sentiment analysis, priority selection, and customer response generation.

This document compares the results and identifies the changes that contributed most to improving output quality.

---

## 2. Prompt Version Comparison

| Evaluation Criteria | V1 | V2 | V3 | V4 |
|---|---|---|---|---|
| Category Classification | Basic | More defined | Consistent | Consistent |
| Priority Classification | Less specific | Clearer definitions | Improved guidelines | Refined guidelines |
| Sentiment Analysis | Basic interpretation | Inconsistent for polite messages | Clear sentiment rules | More precise rules |
| Problem Summary | Basic | Structured | More accurate | Concise |
| Customer Response | General | Professional | More actionable | Concise and relevant |
| Output Consistency | Basic | Improved | High | High |

---

## 3. Test Case Comparison

### Test Case 1 – Duplicate Payment

**Expected classification:**
- Category: Billing
- Priority: High
- Sentiment: Negative

| Prompt Version | Category | Priority | Sentiment |
|---|---|---|---|
| V1 | Billing-related | High | Negative |
| V2 | Billing | High | Negative |
| V3 | Billing | High | Negative |
| V4 | Billing | High | Negative |

**Analysis:**

All four versions identified the duplicate payment issue correctly.

V1 provided a general refund response. V2 improved the professionalism of the response. V3 requested transaction details for verification, and V4 retained this useful action while making the response shorter.

**Best result: V4**

### Test Case 2 – Invoice Download Request

**Expected classification:**
- Category: Billing
- Priority: Low
- Sentiment: Neutral

| Prompt Version | Category | Priority | Sentiment |
|---|---|---|---|
| V1 | Billing-related | Low | Neutral |
| V2 | Billing | Low | Positive |
| V3 | Billing | Low | Neutral |
| V4 | Billing | Low | Neutral |

**Analysis:**

V1 correctly treated the request as a neutral information request.

V2 incorrectly classified the customer's polite language as Positive sentiment.

V3 addressed this issue by introducing an explicit rule stating that polite words such as "please" and "thank you" do not automatically indicate positive sentiment.

V4 retained this rule and produced a clear, practical response.

**Best result: V4**

### Test Case 3 – Delayed Delivery

**Expected classification:**
- Category: Delivery
- Priority: Medium
- Sentiment: Negative

| Prompt Version | Category | Priority | Sentiment |
|---|---|---|---|
| V1 | Delivery-related | High | Negative |
| V2 | Delivery | Medium | Negative |
| V3 | Delivery | Medium | Negative |
| V4 | Delivery | Medium | Negative |

**Analysis:**

V1 assigned High priority to the delayed delivery.

V2 improved the priority classification by identifying the issue as Medium priority.

V3 introduced a clearer priority definition and requested the order number.

V4 maintained the correct classification and produced a more concise response that directly requested the information needed for shipment tracking.

**Best result: V4**

---

## 4. Major Improvements Across Prompt Versions

### V1 – Basic Prompt

The first version used simple instructions to identify the customer's category, priority, sentiment, problem summary, and suitable response.

**Limitation:** It did not provide sufficiently detailed classification rules, which resulted in inconsistent labels and priority decisions.

### V2 – Detailed Classification Instructions

The second version introduced category definitions, priority descriptions, sentiment options, and a structured output format.

**Improvement:** The model generated more organized and professional responses.

**Limitation:** It sometimes interpreted polite language as Positive sentiment instead of Neutral sentiment.

### V3 – Context-Aware Classification

The third version introduced explicit sentiment rules, clearer priority guidelines, and instructions to request relevant customer information.

**Improvement:** It corrected the sentiment classification issue in Test Case 2 and generated more useful customer responses.

**Limitation:** Some responses were still longer than necessary.

### V4 – Final Optimized Prompt

The fourth version refined the previous instructions by adding concise response guidelines, specific information-request rules, and a final quality check.

**Improvement:** It produced consistent classifications and shorter, more relevant customer responses across all three test cases.

---

## 5. What Changed the Results Most?

The most significant improvement came from introducing **explicit classification rules instead of relying on general instructions**.

Three changes had the greatest impact:

### 1. Clear Sentiment Definitions

The instruction that polite words do not automatically indicate Positive sentiment corrected the mistake observed in V2.

This helped the model distinguish between politeness and genuine positive emotions.

### 2. Explicit Priority Guidelines

Defining High, Medium, and Low priority with examples improved consistency.

For example, duplicate financial charges were classified as High priority, while a delayed delivery requiring investigation was classified as Medium priority.

### 3. Specific Customer Response Instructions

Adding rules about requesting transaction details and order numbers improved the usefulness of customer responses.

V4 further improved these responses by emphasizing concise communication and avoiding unnecessary information requests.

---

## 6. Final Evaluation

The project was evaluated using the same three fixed test cases across all four prompt versions.

The final version correctly identified all expected categories, priorities, and sentiments in these three test cases.

| Evaluation Metric | V4 Result |
|---|---|
| Correct Category Classification | 3/3 |
| Correct Priority Classification | 3/3 |
| Correct Sentiment Classification | 3/3 |
| Total Classification Decisions | 9/9 |

**Note:** These results represent the three test cases used in this experiment. They do not establish performance on every possible customer support message.

---

## 7. Conclusion

This project demonstrated how prompt engineering can improve the accuracy, consistency, and usefulness of AI-generated responses through systematic refinement.

Starting with a basic prompt, four versions were developed and tested using identical customer messages.

Each version introduced improvements based on limitations observed in the previous version.

Prompt V4 was selected as the final version because it produced consistent classifications, concise problem summaries, and professional customer responses.

The experiment also demonstrated that clear instructions, well-defined categories, explicit decision rules, and structured output formats play an important role in improving prompt performance.

**Final Outcome:** Prompt V4 was selected as the optimized customer support classification prompt based on its performance across the three fixed test cases.