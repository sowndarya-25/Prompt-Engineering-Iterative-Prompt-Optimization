# Prompt V2 – Test Results

## 1. Overview

This document records the actual outputs generated using Prompt Version 2.

Prompt V2 introduced detailed classification definitions and clearer instructions for identifying the category, priority, sentiment, problem summary, and suggested customer response.

The same three fixed test cases used in Prompt V1 were used again to maintain consistency.

---

## 2. Test Case 1 – Duplicate Payment

### Customer Input

I purchased a subscription yesterday, but my account was charged twice. Please refund the extra payment as soon as possible.

### Actual Output

**A. Category Classification**

**Billing** – The customer was charged twice for a single subscription purchase and is requesting a refund.

**B. Priority Classification**

**High** – The issue involves duplicate financial charges and requires prompt attention.

**C. Sentiment Analysis**

**Negative** – The customer expresses dissatisfaction and urgency regarding the duplicate payment.

**D. Problem Summary**

The customer purchased a subscription yesterday but was charged twice for the same transaction. They are requesting an immediate refund of the extra payment.

**E. Suggested Customer Response**

Dear Customer,

We sincerely apologize for the inconvenience caused by the duplicate charge on your subscription. We understand your concern.

We will investigate the duplicate transaction and initiate a refund for the extra payment as soon as possible. We appreciate your patience and understanding.

Thank you for bringing this to our attention.

### Observation

- Correctly identified the Billing category.
- Assigned High priority because the issue involves a duplicate financial charge.
- Identified the customer's sentiment as Negative.
- Provided a clear and professional response.

---

## 3. Test Case 2 – Invoice Download Request

### Customer Input

Hello, I would like to know where I can download my monthly payment invoice. Thank you.

### Actual Output

**A. Category Classification**

**Billing** – The customer is asking where to download their monthly payment invoice.

**B. Priority Classification**

**Low** – This is a general billing-related information request that does not require urgent intervention.

**C. Sentiment Analysis**

**Positive** – The customer uses polite language and expresses appreciation.

**D. Problem Summary**

The customer wants to know where they can download their monthly payment invoice.

**E. Suggested Customer Response**

Dear Customer,

Thank you for reaching out!

You can download your monthly payment invoice by logging into your account and navigating to the **Billing or Payment History** section. Look for the relevant month and click the **Download Invoice** option.

If you have any difficulty finding your invoice, please let us know. We will be happy to assist you.

### Observation

- Correctly classified the request under Billing.
- Assigned Low priority because it is a general information request.
- Identified the sentiment as Positive.
- Provided practical instructions for downloading the invoice.

---

## 4. Test Case 3 – Delayed Delivery

### Customer Input

My order has not arrived yet. It was supposed to be delivered three days ago, and I haven't received any updates. This is really frustrating.

### Actual Output

**A. Category Classification**

**Delivery** – The customer is experiencing a delayed delivery and has not received any shipment updates.

**B. Priority Classification**

**Medium** – The order is three days overdue, and the customer needs an update and resolution.

**C. Sentiment Analysis**

**Negative** – The customer explicitly expresses frustration and dissatisfaction with the delayed delivery and lack of communication.

**D. Problem Summary**

The customer's order has not arrived despite being scheduled for delivery three days ago. They have also not received any tracking updates and are frustrated by the delay.

**E. Suggested Customer Response**

Dear Customer,

We sincerely apologize for the delay in delivering your order and the lack of updates. We understand how frustrating this situation must be.

We will check the current status of your shipment and coordinate with our delivery team to provide you with an update as soon as possible.

Thank you for your patience and understanding.

### Observation

- Correctly identified the Delivery category.
- Assigned Medium priority to the delayed order.
- Correctly identified the Negative sentiment.
- Provided an empathetic and relevant response.
- The response could be improved by adding a delivery-specific subject line and requesting the order number to track the shipment.

---

## 5. Overall Observations – Prompt V2

Prompt V2 produced more consistent and structured outputs than Prompt V1.

### Improvements Observed

1. Category classification became more consistent.
2. Priority explanations were clearer.
3. Sentiment analysis used the specified sentiment labels.
4. Problem summaries were concise and relevant.
5. Customer responses were more professional and empathetic.
6. The output followed a consistent five-section structure.

### Remaining Limitations

1. The model classified polite language as Positive sentiment in Test Case 2, although Neutral could also be appropriate.
2. The delayed delivery response did not request the order number.
3. The response did not include a delivery-specific subject line.
4. The suggested responses could be more action-oriented.

### Conclusion

Prompt V2 improved the clarity, consistency, and structure of customer support classification compared with Prompt V1. However, some ambiguity in sentiment classification and missing action-oriented details remain. These limitations can be addressed in the next prompt version.