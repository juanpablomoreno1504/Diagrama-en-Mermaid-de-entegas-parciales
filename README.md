# Diagrama-en-Mermaid-de-entegas-parciales
flowchart LR

    SO["Sales Order<br><br>Qty: 10<br>Status: Open<br>Open Qty: 10"]
    
    D1["Delivery 1<br><br>Delivered Qty: 6"]
    
    SO1["Sales Order<br><br>Ordered Qty: 10<br>Delivered Qty: 6<br>Open Qty: 4<br>Status: Open"]
    
    D2["Delivery 2<br><br>Delivered Qty: 4"]
    
    SO2["Sales Order<br><br>Ordered Qty: 10<br>Delivered Qty: 10<br>Open Qty: 0<br>Status: Closed"]

    SO --> D1
    D1 --> SO1
    SO1 --> D2
    D2 --> SO2
