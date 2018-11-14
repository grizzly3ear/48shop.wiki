# Order 
### GET /order/{order_id}  "Show Order History"
    request: {
           -
    }
    response: {
           Order: []
           //แสดง Product จาก
    }

***

### POST /order  "Order a Product"
    request: {
           Address: {},
           CreditCard: {},
           CustomerToken: {},
           Product: {}
    }
    response: {
           Order: {}
    }