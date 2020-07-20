# JPA

### Entities
* Product  
  (id, name, desc, mrp)
* Inventory   
  (id, productId, nodeId, inventory)
* User.   
  (id, name, emailId)
* Order.   
  ( id, userId, count, totalCost, status)
* OrderLine.   
  (id, orderId, productId, qty, status)
  