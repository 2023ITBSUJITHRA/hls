# HLS LIMS Database ER Diagram

```mermaid
erDiagram
    roles ||--o{ users : assigns
    roles ||--o{ staff : defines
    departments ||--o{ staff : contains
    users ||--o| staff : links
    patients ||--o{ test_orders : places
    users ||--o{ test_orders : creates
    test_orders ||--o{ test_order_items : contains
    test_categories ||--o{ lab_tests : groups
    lab_tests ||--o{ test_order_items : references
    test_orders ||--o{ samples : generates
    patients ||--o{ samples : provides
    samples ||--o{ sample_assignments : assigned
    users ||--o{ sample_assignments : executes
    samples ||--o{ processing_history : logs
    test_order_items ||--o{ test_results : records
    samples ||--o{ test_results : tested_from
    test_results ||--o{ result_reviews : verified_by
    test_orders ||--o| lab_reports : produces
    suppliers ||--o{ inventory_items : supplies
    inventory_items ||--o{ stock_transactions : tracks
    test_orders ||--o| invoices : billed_as
    invoices ||--o{ invoice_items : lists
    invoices ||--o{ payments : receives
```
