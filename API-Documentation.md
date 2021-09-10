# Tasks
## Sign up 
Creates and authenticates users.
### Endpoint

```
POST /api/v1/signup
```

The user is created and authenticated.

### Request body schema:

- email (required): string
- password (required): string
- role: integer
   - valid values:
      - 0 for managers
      - 1 for technicians

### Request body sample:

```
{
  "email": "your@email.com",
  "password": "super strong password",
  "role": 0
}
```

### Response sample

`201 Created`

```
{
  "message": "Manager account created successfully",
  "auth_token: 'aBcD123"
}
```

# Notifications
