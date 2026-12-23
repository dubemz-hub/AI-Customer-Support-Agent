
# AI Customer Support Agent – Workflow Diagram

This diagram illustrates how the customer support automation works.

```mermaid
flowchart TD
    A[Customer sends message] --> B[Chat Trigger]
    B --> C[AI Agent - Gemini]
    C <--> D[Simple Memory]
    C <--> E[Google Sheets - Product Inventory]
    C --> F[Customer Response]
    C --> G[Customer Enquiry Tool]
    G --> H[Customer Enquiries Sheet]
```
