# Prompt V3 – Test Results

## 1. Overview

This document records the actual outputs generated using Prompt Version 3.

Prompt V3 introduced improved classification rules, clearer sentiment definitions, priority guidelines, and specific instructions for generating customer responses.

The same three fixed test cases used in V1 and V2 were used again to maintain a fair comparison.

---

## 2. Test Case 1 – Duplicate Payment

### Customer Input

I purchased a subscription yesterday, but my account was charged twice. Please refund the extra payment as soon as possible.

### Actual Output

**A. Category Classification**

**Billing** – The customer was charged twice for a single subscription purchase and is requesting a refund for the extra payment.

**B. Priority Classification**

**High** – Duplicate charges involve a financial issue that requires prompt investigation and attention.

**C. Sentiment Analysis**

**Negative** – The customer expresses urgency by requesting a refund as soon as possible, indicating dissatisfaction with the duplicate charge.

**D. Problem Summary**

The customer purchased a subscription yesterday but was charged twice for the same purchase. They are requesting a refund of the additional payment as soon as possible.

**E. Suggested Customer Response**

We sincerely apologize for the inconvenience caused by the duplicate charge. We understand your concern and appreciate you bringing this to our attention. Our support team will investigate the duplicate transaction and verify the payment details. Kindly share your registered email address and transaction IDs or payment receipts so we can assist you further with the refund process.

### Observation

- Correctly identified the Billing category.
- Assigned High priority to the duplicate payment issue.
- Identified the Negative sentiment.
- Requested relevant transaction details before proceeding with the refund.
- Avoided promising an immediate refund without verification.

---

## 3. Test Case 2 – Invoice Download Request

### Customer Input

Hello, I would like to know where I can download my monthly payment invoice. Thank you.

### Actual Output

**A. Category Classification**

**Billing** – The customer is asking for information about downloading their monthly payment invoice.

**B. Priority Classification**

**Low** – This is a routine billing-related information request that does not require urgent attention.

**C. Sentiment Analysis**

**Neutral** – The customer politely asks a question without expressing satisfaction, dissatisfaction, or frustration.

**D. Problem Summary**

The customer wants to know where they can download their monthly payment invoice.

**E. Suggested Customer Response**

Thank you for reaching out! You can usually download your monthly payment invoice by logging into your account and navigating to the **Billing** or **Payment History** section. Look for the relevant monthly transaction and select the download invoice option. If you have trouble locating it, please let us know, and we will be happy to assist you.

### Observation

- Correctly classified the issue under Billing.
- Assigned Low priority.
- Correctly identified Neutral sentiment.
- Distinguished politeness from actual positive sentiment.
- Provided clear instructions for downloading the invoice.

---

## 4. Test Case 3 – Delayed Delivery

### Customer Input

My order has not arrived yet. It was supposed to be delivered three days ago, and I haven't received any updates. This is really frustrating.

### Actual Output

**A. Category Classification**

**Delivery** – The customer has not received their order despite the expected delivery date having passed, and they have not received any tracking updates.

**B. Priority Classification**

**Medium** – The order is delayed by three days, and the lack of delivery updates requires investigation and follow-up.

**C. Sentiment Analysis**

**Negative** – The customer explicitly expresses frustration about the delayed delivery and lack of updates.

**D. Problem Summary**

The customer's order was expected to arrive three days ago but has not been delivered. They have also not received any updates regarding the shipment and are frustrated by the delay.

**E. Suggested Customer Response**

We sincerely apologize for the delay in delivering your order and the inconvenience caused by the lack of updates. We understand how frustrating this situation can be. Our support team can investigate the shipment status and check for any delivery-related issues. Kindly share your order number so we can look into this matter and provide you with the latest available information.

### Observation

- Correctly identified the Delivery category.
- Assigned Medium priority.
- Correctly identified Negative sentiment.
- Acknowledged the customer's frustration.
- Requested the order number to investigate the shipment.

---

## 5. Overall Observations – Prompt V3

Prompt V3 produced more accurate and context-aware outputs than the previous versions.

### Improvements Observed

1. Sentiment classification became more accurate by distinguishing polite language from genuine positive emotions.
2. Priority classification followed clearer guidelines.
3. The model requested relevant information when necessary.
4. Customer responses became more action-oriented.
5. The model avoided promising unverified refunds or resolution timelines.
6. The output maintained a consistent structure across all test cases.

### Remaining Limitations

1. The customer response for Test Case 1 requests several payment details, which could be simplified.
2. The invoice instructions use general account-navigation guidance rather than verified platform-specific instructions.
3. The responses could be made more concise while retaining empathy and useful information.

### Conclusion

Prompt V3 improved classification accuracy and customer response quality compared with V1 and V2. In particular, it addressed the sentiment classification problem observed in V2 and introduced more useful information-gathering instructions. Further refinement can focus on making responses concise, natural, and directly relevant to the customer's issue.