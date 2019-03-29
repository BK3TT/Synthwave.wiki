# Success Responses Examples

Created Shipment Response

```
{
    "success": "New shipment added."
}
```

Show order by id

```
{
    "id": 16,
    "customer_id": 1,
    "total_price": "15.94",
    "status_id": 4,
    "created_at": "2019-03-28 20:26:58",
    "updated_at": "2019-03-29 18:06:02"
}
```

# Error Responses Example

No order to view 

```
{
    "error": "No order to view."
}
```

Duplicated customer
```
{
    "error": "customer with the email --  laaaurendevlin@gmail.com -- already exists, please try again."
}
```



