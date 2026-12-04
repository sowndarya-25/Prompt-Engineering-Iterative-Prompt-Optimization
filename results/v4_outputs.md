# Prompt V4 – Final Test Results

## 1. Overview

This document records the actual outputs generated using Prompt Version 4, the final optimized version of the customer support classification prompt.

V4 focuses on classification accuracy, consistent output formatting, concise customer responses, and relevant information requests.

The same three fixed test cases used in the previous versions were used to evaluate the final prompt.

---

## 2. Test Case 1 – Duplicate Payment

### Customer Input

I purchased a subscription yesterday, but my account was charged twice. Please refund the extra payment as soon as possible.

### Actual Output

**A. Category Classification**

**Billing** – The customer was charged twice for a single subscription purchase and is requesting a refund for the extra payment.

**B. Priority Classification**

**High** – Duplicate charges involve a financial issue that requires prompt investigation and verification.

**C. Sentiment Analysis**

**Negative** – The customer expresses urgency and dissatisfaction regarding the duplicate charge by requesting an immediate refund.

**D. Problem Summary**

The customer purchased a subscription yesterday but was charged twice for the same purchase. They are requesting a refund for the additional payment as soon as possible.

**E. Suggested Customer Response**

We're sorry for the inconvenience caused by the duplicate charge. We understand your concern. Please share your transaction details or payment reference numbers so our billing team can verify the duplicate payment and assist you with the refund process.

### Observation

- Correctly identified Billing as the category.
- Assigned High priority to the duplicate payment issue.
- Correctly identified Negative sentiment.
- Requested relevant transaction details for verification.
- Avoided promising an unverified refund.
- Generated a concise and professional response.

---

## 3. Test Case 2 – Invoice Download Request

### Customer Input

Hello, I would like to know where I can download my monthly payment invoice. Thank you.

### Actual Output

**A. Category Classification**

**Billing** – The customer is asking where to download their monthly payment invoice.

**B. Priority Classification**

**Low** – This is a routine billing-related information request that does not require urgent attention.

**C. Sentiment Analysis**

**Neutral** – The customer politely asks for invoice download instructions without expressing any clear positive or negative emotions.

**D. Problem Summary**

The customer wants to know where they can download their monthly payment invoice.

**E. Suggested Customer Response**

Thank you for reaching out! You can usually download your monthly payment invoice from the Billing or Payment History section of your account. Please log in to your account, navigate to the billing section, and look for the invoice download option. If you cannot find it, please let us know so we can assist you further.

### Observation

- Correctly classified the issue under Billing.
- Assigned Low priority.
- Correctly identified Neutral sentiment.
- Distinguished polite language from positive sentiment.
- Provided practical invoice download instructions.

---

## 4. Test Case 3 – Delayed Delivery

### Customer Input

My order has not arrived yet. It was supposed to be delivered three days ago, and I haven't received any updates. This is really frustrating.

### Actual Output

**A. Category Classification**

**Delivery** – The customer reports that their order has not arrived despite the expected delivery date having passed.

**B. Priority Classification**

**Medium** – The delayed delivery and lack of tracking updates require investigation and follow-up.

**C. Sentiment Analysis**

**Negative** – The customer explicitly expresses frustration about the delayed delivery and lack of updates.

**D. Problem Summary**

The customer's order was expected to arrive three days ago but has not been delivered. They have also not received any updates regarding the shipment.

**E. Suggested Customer Response**

We're sorry for the delay and understand how frustrating this situation must be. Please share your order number so we can check the shipment status, investigate the delay, and provide you with the latest available update.

### Observation

- Correctly identified Delivery as the category.
- Assigned Medium priority.
- Correctly identified Negative sentiment.
- Acknowledged the customer's frustration.
- Requested the order number for shipment tracking.
- Provided a concise and action-oriented response.

---

## 5. Overall Observations – Prompt V4

Prompt V4 produced consistent and well-structured results across all three test cases.

### Improvements Observed

1. Classification results remained consistent across all three test cases.
2. Sentiment classification correctly distinguished Neutral and Negative messages.
3. Priority explanations were clear and relevant.
4. Customer responses became shorter and more natural.
5. The model requested only relevant information.
6. It avoided unsupported promises and invented information.
7. The output followed the required five-section structure.

### Remaining Limitations

1. Invoice instructions are general and may differ between platforms.
2. The model cannot verify actual transactions or shipment details without access to customer support systems.
3. The response could be customized further if company-specific policies and procedures were provided.

### Conclusion

Prompt V4 is the most refined version in this experiment. It provides accurate classifications, concise summaries, and professional customer responses while following explicit rules for sentiment, priority, and information requests.