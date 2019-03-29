# Example Calls 

### Create Order

URL:
``
http://localhost:3333/api/Order/create;
``

Payload: 

```
{
    "customer_id": "1",
    "products": [
        {
            "product_id": "1",
            "price": "9.99",
            "quantity": 1
        },
        {
            "product_id": "2",
            "price": "5.95",
            "quantity": "1"
        }
    ]
}
```

### Get Customers

URL: 
``
http://localhost:3333/api/Customer/filter/?when=today&type=date&order=ASC
``