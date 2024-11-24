{
  "GET": {
    "path": "/transactions?filter=year",
    "description": "Retrieve transactions for the current year.",
    "request": {
      "queryParameters": {
        "filter": "year"
      }
    },
    "response": {
      "200": {
        "description": "Transactions retrieved successfully.",
        "example": [
          {
            "id": 12,
            "type": "Revenue",
            "amount": 10000,
            "date": "2024-01-15",
            "category": "Bonus"
          },
          {
            "id": 13,
            "type": "Expenses",
            "amount": 450,
            "date": "2024-03-20",
            "category": "Medical"
          },
          {
            "id": 14,
            "type": "Expenses",
            "amount": 250,
            "date": "2024-07-25",
            "category": "Travel"
          },
          {
            "id": 15,
            "type": "Revenue",
            "amount": 2000,
            "date": "2024-09-10",
            "category": "Freelance"
          }
        ]
      },
      "404": {
        "description": "No transactions found.",
        "example": {
          "error": "No transactions found for the current year."
        }
      }
    }
  }
}
