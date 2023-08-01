# Jolt-Questions

### 1. 

#### Input Json

```
{
  "orders": [
    {
      "orderId": 1,
      "orderDate": "2022-02-20T12:34:56Z",
      "customer": {
        "customerId": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "johndoe@example.com",
        "address": {
          "street": "123 Main St",
          "city": "Anytown",
          "state": "CA",
          "zip": "12345"
        }
      },
      "items": [
        {
          "itemId": 1,
          "name": "Product A",
          "quantity": 2,
          "price": 10.0
        },
        {
          "itemId": 2,
          "name": "Product B",
          "quantity": 1,
          "price": 20.0
        }
      ]
    },
    {
      "orderId": 2,
      "orderDate": "2022-02-21T09:12:34Z",
      "customer": {
        "customerId": 2,
        "firstName": "Jane",
        "lastName": "Smith",
        "email": "janesmith@example.com",
        "address": {
          "street": "456 Oak St",
          "city": "Somewhere",
          "state": "NY",
          "zip": "67890"
        }
      },
      "items": [
        {
          "itemId": 3,
          "name": "Product C",
          "quantity": 3,
          "price": 15.0
        }
      ]
    }
  ]
}

```

#### Output Json

```
{
  "orders": [
    {
      "orderId": 1,
      "orderDate": "2022-02-20T12:34:56Z",
      "customer": {
        "customerId": 1,
        "fullName": "John Doe",
        "email": "johndoe@example.com",
        "address": "123 Main St, Anytown, CA 12345"
      },
      "items": [
        {
          "itemId": 1,
          "name": "Product A",
          "quantity": 2,
          "price": 10.0
        },
        {
          "itemId": 2,
          "name": "Product B",
          "quantity": 1,
          "price": 20.0
        }
      ],
      "total": 40.0
    },
    {
      "orderId": 2,
      "orderDate": "2022-02-21T09:12:34Z",
      "customer": {
        "customerId": 2,
        "fullName": "Jane Smith",
        "email": "janesmith@example.com",
        "address": "456 Oak St, Somewhere, NY 67890"
      },
      "items": [
        {
          "itemId": 3,
          "name": "Product C",
          "quantity": 3,
          "price": 15.0
        }
      ],
      "total": 45.0
    }
  ]
}

```

### 2. 


#### Input Json

```
{
  "name": "John",
  "age": 35,
  "city": "New York"
}

```

#### Output Json

```
{
  "Name": "John",
  "Age": 35,
  "City": "New York"
}

```

### 3. 

#### Input Json
```
{
  "name": "John",
  "age": 35,
  "city": "New York",
  "phone": "+1-555-123-4567"
}
```

#### Output Json
```
{
  "Name": "John",
  "Age": 35,
  "Contact": {
    "City": "New York",
    "Phone": "+1-555-123-4567"
  }
}
```

### 4. 

#### Input Json

```
{
  "name": "John",
  "age": 35,
  "hobbies": [
    "reading",
    "movies",
    "travel"
  ]
}
```

#### Output Json

```
{
  "Name": "John",
  "Age": 35,
  "Hobbies": [
    {
      "Name": "reading"
    },
    {
      "Name": "movies"
    },
    {
      "Name": "travel"
    }
  ]
}
```

### 5. 

#### Input Json
```
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "johndoe@example.com",
  "address": {
    "street": "123 Main St",
    "city": "Anytown",
    "state": "CA",
    "zip": "12345"
  }
}
```
#### Output Json

```
{
  "fullName": "John Doe",
  "email": "johndoe@example.com",
  "city": "Anytown",
  "zip": "12345"
}

```

### 6. 

#### Input Json

```
{
  "users": [
    {
      "name": "John Doe",
      "age": 35,
      "address": {
        "street": "123 Main St",
        "city": "Anytown",
        "state": "CA",
        "zip": "12345"
      },
      "hobbies": [
        {
          "name": "reading",
          "type": "indoor"
        },
        {
          "name": "hiking",
          "type": "outdoor"
        }
      ]
    },
    {
      "name": "Jane Doe",
      "age": 30,
      "address": {
        "street": "456 First St",
        "city": "Othertown",
        "state": "NY",
        "zip": "67890"
      },
      "hobbies": [
        {
          "name": "swimming",
          "type": "outdoor"
        },
        {
          "name": "painting",
          "type": "indoor"
        }
      ]
    }
  ]
}

```

#### Output Json

```
[  {  
    "Name": "John Doe",
    "Address": "123 Main St, Anytown, CA 12345", 
    "Hobbies": [ "reading", "hiking" ]
  },
  {
    "Name": "Jane Doe",
    "Address": "456 First St, Othertown, NY 67890",
    "Hobbies": [
      "swimming",
      "painting"
    ]
  }
]
```

### 7. 

#### Input Json
```
{
  "students": [
    {
      "name": "John Doe",
      "age": 23,
      "email": "john.doe@example.com"
    },
    {
      "name": "Jane Smith",
      "age": 25,
      "email": "jane.smith@example.com"
    }
  ]
}

```

#### Output Json
```
[  {   
        "Name": "John Doe",   
        "Age": 23,  
        "Domain": "example.com" 
    },  
    {   
        "Name": "Jane Smith", 
        "Age": 25,   
        "Domain": "example.com" 
    }
]

```
### 8. 

#### Input Json
```
{
  "employees": [
    {
      "name": "John Doe",
      "salary": 50000,
      "department": "Sales"
    },
    {
      "name": "Jane Smith",
      "salary": 60000
    },
    {
      "name": "Bob Johnson",
      "department": "IT"
    }
  ]
}

```
#### Output Json
```
{
  "employees": [
    {
      "name": "John Doe",
      "salary": 50000,
      "department": "Sales",
      "bonus": 1000
    },
    {
      "name": "Jane Smith",
      "salary": 60000,
      "department": "Marketing",
      "bonus": 1500
    },
    {
      "name": "Bob Johnson",
      "salary": 45000,
      "department": "IT",
      "bonus": 900
    }
  ],
  "totalBonus": 3400
}

```

### 9. 


#### Input Json
```
{
  "name": "John",
  "age": 30,
  "address": {
    "street": "123 Main St",
    "city": "Anytown",
    "state": "CA",
    "zip": "12345"
  }
}

```

#### Output Json
```
{
  "name": "John",
  "age": 30,
  "address": {
    "street": "123 Main St",
    "city": "Anytown",
    "zip": "12345"
  }
}

```

### 10. 

#### Input Json
```
{
  "name": "John Smith",
  "age": 35,
  "address": {
    "street": "123 Main St",
    "city": "Anytown",
    "state": "CA",
    "zip": "12345"
  },
  "phone_numbers": [
    {
      "type": "home",
      "number": "555-1234"
    },
    {
      "type": "work",
      "number": "555-5678"
    }
  ]
}

```

#### Output Json
```
{
  "first_name": "John",
  "last_name": "Smith",
  "age": 35,
  "address": {
    "street": "123 Main St",
    "city": "Anytown",
    "state": "CA",
    "zip": "12345"
  },
  "phone_numbers": [
    {
      "type": "home",
      "number": "555-1234"
    },
    {
      "type": "work",
      "number": "555-5678"
    }
  ],
  "phone_number_count": 2
}

```




### 11.
#### Input JSON
```
{
  "items": [
    {
      "name": "item1",
      "value": 10
    },
    {
      "name": "item2",
      "value": 20
    }
  ]
}

```
#### Output JSON
```
{
  "items": [
    {
      "itemName": "item1",
      "itemValue": 10
    },
    {
      "itemName": "item2",
      "itemValue": 20
    }
  ]
}
```

### 12.

#### Input JSON
```
{
  "employee": {
    "firstName": "John",
    "lastName": "Doe",
    "address": {
      "street": "123 Main St",
      "city": "Anytown",
      "state": "CA",
      "zip": "12345"
    },
    "phones": [
      {
        "type": "home",
        "number": "555-555-1234"
      },
      {
        "type": "work",
        "number": "555-555-5678"
      }
    ]
  }
}


```


#### Output JSON
```
{
  "name": "John Doe",
  "address": "123 Main St, Anytown, CA 12345",
  "phoneNumbers": [
    {
      "type": "home",
      "number": "555-555-1234"
    },
    {
      "type": "work",
      "number": "555-555-5678"
    }
  ]
}

```

### 13.

#### Input JSON
```
{
  "employees": [
    {
      "id": "001",
      "name": "John",
      "department": "HR"
    },
    {
      "id": "002",
      "name": "Jane",
      "department": "Sales"
    },
    {
      "id": "003",
      "name": "Bob",
      "department": "IT"
    }
  ]
}

```


#### Output JSON
```
{
  "employees": {
    "001": {
      "name": "John",
      "department": "HR"
    },
    "002": {
      "name": "Jane",
      "department": "Sales"
    },
    "003": {
      "name": "Bob",
      "department": "IT"
    }
  }
}
```


### 14.

#### Input JSON
```
{
  "employees": [
    {
      "id": "001",
      "name": "John",
      "department": "HR",
      "phone": [
        {
          "type": "home",
          "number": "555-555-1234"
        },
        {
          "type": "work",
          "number": "555-555-5678"
        }
      ]
    },
    {
      "id": "002",
      "name": "Jane",
      "department": "Sales",
      "phone": [
        {
          "type": "home",
          "number": "555-555-4567"
        },
        {
          "type": "work",
          "number": "555-555-8901"
        }
      ]
    }
  ]
}

```


#### Output JSON
```
{
  "employees": [
    {
      "id": "001",
      "name": "John",
      "department": "HR",
      "homePhone": "555-555-1234",
      "workPhone": "555-555-5678"
    },
    {
      "id": "002",
      "name": "Jane",
      "department": "Sales",
      "homePhone": "555-555-4567",
      "workPhone": "555-555-8901"
    }
  ]
}

```

### 15.

#### Input JSON
```
{
  "orders": [
    {
      "id": "order1",
      "date": "2022-01-01T00:00:00Z",
      "customerId": "customer1",
      "items": [
        {
          "id": "item1",
          "name": "Product 1",
          "price": 10,
          "quantity": 2
        },
        {
          "id": "item2",
          "name": "Product 2",
          "price": 20,
          "quantity": 1
        }
      ],
      "totalPrice": 40
    },
    {
      "id": "order2",
      "date": "2022-02-01T00:00:00Z",
      "customerId": "customer1",
      "items": [
        {
          "id": "item3",
          "name": "Product 3",
          "price": 30,
          "quantity": 3
        }
      ],
      "totalPrice": 90
    },
    {
      "id": "order3",
      "date": "2022-03-01T00:00:00Z",
      "customerId": "customer2",
      "items": [
        {
          "id": "item4",
          "name": "Product 4",
          "price": 40,
          "quantity": 4
        }
      ],
      "totalPrice": 160
    }
  ]
}


```


#### Output JSON
```
{
  "customers": [
    {
      "id": "customer1",
      "name": "John Smith",
      "totalAmount": 130,
      "orders": [
        {
          "id": "order1",
          "date": "2022-01-01T00:00:00Z",
          "items": [
            {
              "id": "item1",
              "name": "Product 1",
              "price": 10,
              "quantity": 2
            },
            {
              "id": "item2",
              "name": "Product 2",
              "price": 20,
              "quantity": 1
            }
          ],
          "totalPrice": 40
        },
        {
          "id": "order2",
          "date": "2022-02-01T00:00:00Z",
          "items": [
            {
              "id": "item3",
              "name": "Product 3",
              "price": 30,
              "quantity": 3
            }
          ],
          "totalPrice": 90
        }
      ]
    },
    {
      "id": "customer2",
      "name": "Jane Doe",
      "totalAmount": 160,
      "orders": [
        {
          "id": "order3",
          "date": "2022-03-01T00:00:00Z",
          "items": [
            {
              "id": "item4",
              "name": "Product 4",
              "price": 40,
              "quantity": 4
            }
          ],
          "totalPrice": 160
        }
      ]
    }
  ]
}

```

### 16.

#### Input Json
```
{
  "employees": [
    {
      "id": "1001",
      "name": "John Doe",
      "age": 25,
      "skills": [
        {
          "name": "Java",
          "level": "Intermediate"
        },
        {
          "name": "Python",
          "level": "Expert"
        }
      ]
    },
    {
      "id": "1002",
      "name": "Jane Doe",
      "age": 30,
      "skills": [
        {
          "name": "Java",
          "level": "Expert"
        }
      ]
    }
  ]
}

```

#### Output Json
```
{
  "Java": {
    "Intermediate": [
      "John Doe"
    ],
    "Expert": [
      "Jane Doe",
      "John Doe"
    ]
  },
  "Python": {
    "Expert": [
      "John Doe"
    ]
  }
}

```


### 17.

#### Input Json

```
{
  "products": [
    {
      "id": "1001",
      "name": "Product 1",
      "price": 10.99
    },
    {
      "id": "1002",
      "name": "Product 2",
      "price": 15.99,
      "available": true
    },
    {
      "id": "1003",
      "name": "Product 3",
      "price": 20.99,
      "available": false
    }
  ]
}

```

#### Output Json

```
{
  "products": [
    {
      "id": "1001",
      "name": "Product 1",
      "price": 10.99,
      "available": false
    },
    {
      "id": "1002",
      "name": "Product 2",
      "price": 15.99,
      "available": true
    },
    {
      "id": "1003",
      "name": "Product 3",
      "price": 20.99,
      "available": false
    }
  ]
}

```

### 18.

#### Input Json

```
{
  "employees": [
    {
      "name": "John",
      "age": 30,
      "salary": 5000
    },
    {
      "name": "Jane",
      "age": 35,
      "salary": 6000
    },
    {
      "name": "Bob",
      "age": 40,
      "salary": 7000
    }
  ]
}


```

#### Output Json

```
{
  "employees": [
    {
      "name": "John",
      "age": 30,
      "salary": 5500
    },
    {
      "name": "Jane",
      "age": 35,
      "salary": 6600
    },
    {
      "name": "Bob",
      "age": 40,
      "salary": 7700
    }
  ]
}

```

### 19.

#### Input Json

```
{
  "products": [
    {
      "id": "1001",
      "name": "Product 1",
      "price": 10.99
    },
    {
      "id": "1002",
      "name": "Product 2",
      "price": 15.99
    },
    {
      "id": "1003",
      "name": "Product 3",
      "price": 20.99
    }
  ]
}

```

#### Output Json

```
{
  "products": [
    {
      "id": "1001",
      "name": "Product 1",
      "price": 10.99
    },
    {
      "id": "1002",
      "name": "Product 2",
      "price": 31.98
    },
    {
      "id": "1003",
      "name": "Product 3",
      "price": 41.98
    }
  ]
}


```

### 20.

#### Input Json

```
{
  "employees": [
    {
      "name": "John",
      "age": 30,
      "department": {
        "id": 1,
        "name": "Sales"
      }
    },
    {
      "name": "Jane",
      "age": 35,
      "department": {
        "id": 2,
        "name": "Marketing"
      }
    },
    {
      "name": "Bob",
      "age": 40,
      "department": {
        "id": 1,
        "name": "Sales"
      }
    }
  ]
}

```

#### Output Json

```
{
  "departments": [
    {
      "id": 1,
      "name": "Sales",
      "employees": [
        {
          "name": "John",
          "age": 30
        },
        {
          "name": "Bob",
          "age": 40
        }
      ]
    },
    {
      "id": 2,
      "name": "Marketing",
      "employees": [
        {
          "name": "Jane",
          "age": 35
        }
      ]
    }
  ]
}

```




### 21. 

#### Input Json
```
{
  "restaurant": {
    "rating": {
      "value": 3
    },
    "address": {
      "value": "India"
    }
  }
}
```

#### Output Json
```
{
  "Restaurant Rating" : 3
}

```

### 22. 

#### Input Json
```
[
  {
    "restaurant": {
      "rating": {
        "value": 9
      },
      "address": {
        "value": "India"
      }
    }
  },
  {
    "restaurant": {
      "rating": {
        "value": 7
      },
      "address": {
        "value": "United States"
      }
    }
  }
]
```

#### Output Json

```
[ {
  "Restaurant Rating" : 9
}, {
  "Restaurant Rating" : 7
} ]

```

### 23.

#### Input Json
```
[
  {
    "restaurant": {
      "rating": {
        "value": 9
      },
      "address": {
        "value": "India"
      }
    }
  },
  {
    "restaurant": {
      "rating": {
        "value": 7
      },
      "address": {
        "value": "United States"
      }
    }
  }
]
```

#### Output Json

```
[ {
  "Restaurant Rating" : 9,
  "Restaurant Country" : "India"
}, {
  "Restaurant Rating" : 7,
  "Restaurant Country" : "United States"
} ]
```

### 24.

#### Input Json
```
[
  {
    "restaurant": {
      "rating": {
        "value": 9
      },
      "address": {
        "value": "India"
      }
    },
    "itemsList": [
      {
        "itemName": "Example 11",
        "itemPrice": 120
      },
      {
        "itemName": "Example 12",
        "itemPrice": 150
      }
    ]
  },
  {
    "restaurant": {
      "rating": {
        "value": 7
      },
      "address": {
        "value": "United States"
      }
    },
    "itemsList": [
      {
        "itemName": "Example 21",
        "itemPrice": 100
      },
      {
        "itemName": "Example 22",
        "itemPrice": 190
      }
    ]
  }
]
```

#### Output Json

```
[ {
  "Restaurant Rating" : 9,
  "Restaurant Country" : "India",
  "Dish Name" : [ "Example 11", "Example 12" ],
  "Dish Price" : [ 120, 150 ]
}, {
  "Restaurant Rating" : 7,
  "Restaurant Country" : "United States",
  "Dish Name" : [ "Example 21", "Example 22" ],
  "Dish Price" : [ 100, 190 ]
} ]
```

### 25.

#### Input Json
```
[
  {
    "restaurant": {
      "rating": {
        "value": 9
      },
      "address": {
        "value": "India"
      }
    },
    "itemsList": [
      {
        "itemName": "Example 11",
        "itemPrice": 120
      },
      {
        "itemName": "Example 12",
        "itemPrice": 150
      }
    ]
  },
  {
    "restaurant": {
      "rating": {
        "value": 7
      },
      "address": {
        "value": "United States"
      }
    },
    "itemsList": [
      {
        "itemName": "Example 21",
        "itemPrice": 100
      },
      {
        "itemName": "Example 22",
        "itemPrice": 190
      }
    ]
  }
]
```

#### Output Json

```
[ {
  "Restaurant Rating" : 9,
  "Restaurant Country" : "India",
  "Dishes" : [ {
    "Dish Name" : "Example 11",
    "Dish Price" : 120
  }, {
    "Dish Name" : "Example 12",
    "Dish Price" : 150
  } ]
}, {
  "Restaurant Rating" : 7,
  "Restaurant Country" : "United States",
  "Dishes" : [ {
    "Dish Name" : "Example 21",
    "Dish Price" : 100
  }, {
    "Dish Name" : "Example 22",
    "Dish Price" : 190
  } ]
} ]
```

### 26.

#### Input Json
```
[
  {
    "returnId": "10051",
    "returnQuantity": 2,
    "returnPrice": 100,
    "returnTax": 12.56
  },
  {
    "returnId": "10052",
    "returnQuantity": 25,
    "returnPrice": 35,
    "returnTax": 29.85
  }
]
```

#### Output Json

```
[ {
  "Return Id" : "10051",
  "Return Amount" : 200.0,
  "Return Total Amount" : 212.56
}, {
  "Return Id" : "10052",
  "Return Amount" : 875.0,
  "Return Total Amount" : 904.85
} ]
```

### 27. 

#### Input Json 
```
[
  {
    "returnId": "10051",
    "returnQuantity": 2,
    "returnPrice": 100,
    "returnTax": 12.56,
    "country": "USA"
  },
  {
    "returnId": "10052",
    "returnQuantity": 25,
    "returnPrice": 35,
    "returnTax": 29.85,
    "country": "CA"
  },
  {
    "returnId": "10053",
    "returnQuantity": 5,
    "returnPrice": 55,
    "returnTax": 9.85,
    "country": ""
  }
]
```

#### Output Json
```
[ {
  "Return Id" : "10051",
  "Return Amount" : 200.0,
  "Return Total Amount" : 212.56,
  "Country" : "United States of America"
}, {
  "Return Id" : "10052",
  "Return Amount" : 875.0,
  "Return Total Amount" : 904.85,
  "Country" : "Canada"
}, {
  "Return Id" : "10053",
  "Return Amount" : 275.0,
  "Return Total Amount" : 284.85,
  "Country" : "NA"
} ]
```

### 28. 

#### Input Json 
```
[
  {
    "returnId": "151",
    "returnItemAdjustments": [
      {
        "returnItemSeqId": "00001",
        "amount": 28.64,
        "returnAdjustmentTypeId": "RET_SALES_TAX_ADJ",
        "description": "Return Sales Tax",
        "createdDate": null,
        "returnId": "151",
        "returnAdjustmentId": "",
        "comments": "Return Sales Tax",
        "shipGroupSeqId": null
      },
      {
        "returnItemSeqId": "00001",
        "amount": 58.64,
        "returnAdjustmentTypeId": "RET_SALES_TAX_ADJ",
        "description": "Return Sales Tax",
        "createdDate": null,
        "returnId": "151",
        "returnAdjustmentId": "",
        "comments": "Return Sales Tax",
        "shipGroupSeqId": null
      }
    ]
  },
  {
    "returnId": "152",
    "returnItemAdjustments": [
      {
        "returnItemSeqId": "00002",
        "amount": 38.64,
        "returnAdjustmentTypeId": "RET_SALES_TAX_ADJ",
        "description": "Return Sales Tax",
        "createdDate": null,
        "returnId": "152",
        "returnAdjustmentId": "",
        "comments": "Return Sales Tax",
        "shipGroupSeqId": null
      }
    ]
  }
]
```

#### Output Json

```
[ {
  "returnId" : "151",
  "returnTax" : 87.28
}, {
  "returnId" : "152",
  "returnTax" : 38.64
} ]
```

### 29.

#### Input Json
```
{
  "person": {
    "name": "John Doe",
    "age": 30,
    "address": {
      "city": "New York",
      "state": "NY"
    }
  }
}

```

#### Output Json
```
{
  "person_name": "John Doe",
  "person_age": 30,
  "person_address_city": "New York",
  "person_address_state": "NY"
}

```

### 30. 

#### Input Json
```
{
  "person": {
    "name": "John Doe",
    "age": 30,
    "address": {
      "city": "New York",
      "state": "NY"
    }
  }

  "employee": {
    "name": "Jane Doe",
    "salary": 50000,
    "office": {
      "city": "San Francisco",
      "state": "CA"
    }
  }
}

```

#### Output Json
```
{
  "name": "John Doe",
  "office_city": "San Francisco",
  "office_state": "CA"
}

```

### 31. 


#### Input Json
```
{
  "items": [
    {
      "id": "1",
      "name": "Book",
      "prices": [
        {"currency": "USD", "value": 10},
        {"currency": "EUR", "value": 8}
      ]
    },
    {
      "id": "2",
      "name": "Pen",
      "prices": [
        {"currency": "USD", "value": 2},
        {"currency": "EUR", "value": 1.5}
      ]
    }
  ]
}

```

#### Output Json
```
{
  "1_USD": 10,
  "1_EUR": 8,
  "2_USD": 2,
  "2_EUR": 1.5
}
```

### 32. 

#### Input Json
```
{
  "data": [
    {
      "x": "A",
      "y": "1",
      "value": 10
    },
    {
      "x": "A",
      "y": "2",
      "value": 20
    },
    {
      "x": "B",
      "y": "1",
      "value": 30
    },
    {
      "x": "B",
      "y": "2",
      "value": 40
    }
  ]
}
```

#### Output Json
```
{
  "A": {
    "1": 10,
    "2": 20
  },
  "B": {
    "1": 30,
    "2": 40
  }
}
```

### 33. 

#### Input Json
```
{
  "id": 1,
  "name": "John",
  "hobbies": [
    {
      "name": "reading",
      "level": "advanced"
    },
    {
      "name": "swimming",
      "level": "beginner"
    }
  ]
}
```

#### Output Json
```
[  {    
        "id": 1,    "name": "John",
        "hobby_name": "reading",
        "hobby_level": "advanced"  
    },
    {    
        "id": 1,    "name": "John",
        "hobby_name": "swimming",
        "hobby_level": "beginner"
    }
]
```

### 34. 

#### Input Json
```
{
  "name": "John",
  "hobby_1": "reading",
  "level_1": "advanced",
  "hobby_2": "swimming",
  "level_2": "beginner"
}
```

#### Output Json
```
{
  "name": "John",
  "hobbies": [
    {
      "name": "reading",
      "level": "advanced"
    },
    {
      "name": "swimming",
      "level": "beginner"
    }
  ]
}
```


