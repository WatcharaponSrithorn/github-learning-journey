# ER Diagram
```mermaid
erDiagram
    RuleType ||--o{ Rule : "เป็นต้นแบบของ"
    Rule ||--|{ RuleVersion : "มีเวอร์ชัน"
    Role ||--o{ User : "กำหนดให้"
    User ||--o{ UploadBatch : "อัปโหลด"
    User ||--o{ RuleVersion : "แก้ไขกฎ"
    User ||--o{ AuditLog : "ทำรายการ"
```
