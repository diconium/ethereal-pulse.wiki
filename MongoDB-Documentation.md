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
  "users": {
    "user_id": "ObjectId",
    "email": "string",
    "password": "string",
    "emails": "Email[]",
    "groups": "Group[]",
    "templates": "Template[]",
    "api_keys": "ApiKey[]"
  },
  "groups": {
    "group_id": "ObjectId",
    "name": "string",
    "recipients": "Recipient[]"
  },
  "api_keys": {
    "api_key_id": "ObjectId",
    "permission": "string",
    "name": "string",
    "created_at": "Date",
    "domain_id": "string",
    "token": "string"
  },
  "templates": {
    "template_id": "ObjectId",
    "name": "string",
    "subject": "string",
    "html": "string"
  },
  "integrations": {
    "integration_id": "ObjectId",
    "smtp_port": "string",
    "host": "string",
    "config_key": "string"
  },
  "emails": {
    "email_id": "ObjectId",
    "subject": "string",
    "content": "string",
    "recipients": "string[]",
    "cc": "string[]",
    "bcc": "string[]"
  },
  "recipients": {
    "recipient_id": "ObjectId",
    "email": "string",
    "first_name": "string",
    "last_name": "string",
    "created_at":"Date",
    "unsubscribed": "bool"
  }
}
```

The JSON file contains all the entities, their attributes, and the relationships in a structured format.
