```mermaid
flowchart LR

    SO["🛒 Sales Order<br><br>Qty: 10<br>Status: Open<br>Open Qty: 10"]

    D1["🚚 Delivery 1<br><br>Qty: 4"]

    S1["Sales Order<br><br>Ordered: 10<br>Delivered: 4<br>Open Qty: 6<br>Status: Open"]

    D2["🚚 Delivery 2<br><br>Qty: 3"]

    S2["Sales Order<br><br>Ordered: 10<br>Delivered: 7<br>Open Qty: 3<br>Status: Open"]

    D3["🚚 Delivery 3<br><br>Qty: 3"]

    S3["Sales Order<br><br>Ordered: 10<br>Delivered: 10<br>Open Qty: 0<br>Status: Closed"]

    SO --> D1
    D1 --> S1
    S1 --> D2
    D2 --> S2
    S2 --> D3
    D3 --> S3
```
