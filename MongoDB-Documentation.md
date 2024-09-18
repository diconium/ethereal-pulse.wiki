# Entity-Relationship Model

## Overview

This document provides an overview of the Entity-Relationship (ER) model for our database. The ER model illustrates the key entities, relationships, and attributes that form the structure of our database.

## ER Diagram
![image](https://github.com/user-attachments/assets/8afcbb4a-690b-4976-8f54-8ae9afc4b094)

*Figure 1: Entity-Relationship Diagram*

The above diagram provides a visual representation of the entities and their relationships within the database.

## ER Model JSON

For a detailed, machine-readable representation of the ER model:

```json
{
  "User": {
    "lastName": "string",
    "firstName": "string",
    "password_hash": "string",
    "relationships": {
      "ApiKey": {
        "type": "1:N",
        "ref": "ApiKey"
      },
      "RecipientsGroup": {
        "type": "1:N",
        "ref": "RecipientsGroup"
      },
      "Template": {
        "type": "1:N",
        "ref": "Template"
      },
      "Email": {
        "type": "1:N",
        "ref": "Email"
      }
    }
  },
  "ApiKey": {
    "name": "string",
    "token": "string",
    "userId": {
      "ref": "User"
    },
    "domainId": {
      "ref": "Domain"
    },
    "createdAt": "datetime",
    "permission": "string"
  },
  "RecipientsGroup": {
    "name": "string",
    "userId": {
      "ref": "User"
    },
    "recipients": {
      "ref": "Recipient"
    }
  },
  "Recipient": {
    "email": "string",
    "firstName": "string",
    "lastName": "string",
    "createdAt": "datetime",
    "unsubscribed": "boolean"
  },
  "Template": {
    "name": "string",
    "html": "string",
    "userId": {
      "ref": "User"
    },
    "subject": "string"
  },
  "Email": {
    "cc": "string",
    "bcc": "string",
    "from": "string",
    "html": "string",
    "status": "string",
    "userId": {
      "ref": "User"
    },
    "subject": "string",
    "headers": "object",
    "recipients": {
      "ref": "Recipient"
    },
    "deliveryID": "string",
    "attachments": "array"
  }
}
```

The JSON file contains all the entities, their attributes, and the relationships in a structured format.
