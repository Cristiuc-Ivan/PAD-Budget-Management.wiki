{
  "GET": {
    "path": "/transactions?filter=custom",
    "description": "Retrieve transactions for a custom date range.",
    "request": {
      "queryParameters": {
        "filter": "custom",
        "startDate": "2024-01-01",
        "endDate": "2024-12-31"
      }
    },
    "response": {
      "200": {
        "description": "Transactions retrieved successfully.",
        "example": [
          {
            "id": 16,
            "type": "Revenue",
            "amount": 3000,
            "date": "2024-05-01",
            "category": "Stock Dividends"
          },
          {
            "id": 17,
            "type": "Expenses",
            "amount": 800,
            "date": "2024-05-10",
            "category": "Vacation"
          },
          {
            "id": 18,
            "type": "Expenses",
            "amount": 60,
            "date": "2024-05-15",
            "category": "Transport"
          },
          {
            "id": 19,
            "type": "Revenue",
            "amount": 4000,
            "date": "2024-05-20",
            "category": "Freelance"
          },
          {
            "id": 20,
            "type": "Expenses",
            "amount": 150,
            "date": "2024-05-25",
            "category": "Groceries"
          }
        ]
      },
      "400": {
        "description": "Invalid date range or missing parameters.",
        "example": {
          "error": "Invalid date range. Please provide valid startDate and endDate."
        }
      }
    }
  }
}
