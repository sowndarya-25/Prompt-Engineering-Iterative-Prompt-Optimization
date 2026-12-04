# Fixed Test Inputs

## 1. Purpose

This document contains the fixed customer support messages used to evaluate all four prompt versions.

The same test inputs were used in V1, V2, V3, and V4 to ensure a fair comparison and identify improvements in prompt performance.

## 2. Test Case 1 – Duplicate Payment

**Customer Message:**

I purchased a subscription yesterday, but my account was charged twice. Please refund the extra payment as soon as possible.

**Expected Classification:**

- Category: Billing
- Priority: High
- Sentiment: Negative

**Reason:**

The customer reports a duplicate subscription charge and requests an urgent refund.

---

## 3. Test Case 2 – Invoice Download Request

**Customer Message:**

Hello, I would like to know where I can download my monthly payment invoice. Thank you.

**Expected Classification:**

- Category: Billing
- Priority: Low
- Sentiment: Neutral

**Reason:**

The customer is asking for invoice download instructions. The message is polite but does not express clear positive or negative emotions.

---

## 4. Test Case 3 – Delayed Delivery

**Customer Message:**

My order has not arrived yet. It was supposed to be delivered three days ago, and I haven't received any updates. This is really frustrating.

**Expected Classification:**

- Category: Delivery
- Priority: Medium
- Sentiment: Negative

**Reason:**

The customer's order is three days overdue, there are no tracking updates, and the customer explicitly expresses frustration.

---

## 5. Testing Rules

1. Use these exact three customer messages for all four prompt versions.
2. Do not modify the customer messages between tests.
3. Run each test case separately using the respective prompt version.
4. Preserve the actual AI-generated outputs.
5. Compare the results based on category, priority, sentiment, summary, and customer response.

## 6. Expected Outcome

The optimized prompt should correctly identify the customer's issue, assign an appropriate priority, understand the customer's sentiment, summarize the problem, and generate a relevant professional response.