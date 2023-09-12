Blamer has 4 main scenarios:
1. Register Chat ID
2. Add new Token
3. Scheduled Token Validation
4. Read Notifications

### Register Chat ID

```
Primary Actor: The User.
Flow:
  The User triggers the System.
  The System registers the User as a Chat.
```

![register-chat-id](https://github.com/Blamer-io/docs/blob/master/diagrams/register-chat.svg)

### Add new Token

```
Primary Actor: The User.
Flow:
  The User provides Token and Token alias.
  The System validates and saves the Token and Token alias with an active status.
  The System responds to the User on Token alias status.
Extensions:
  1. The User provides an invalid Token.
     The System responds with a validation error.
```

![new-token](https://github.com/Blamer-io/docs/blob/master/diagrams/add-token.svg)

### Scheduled Token Validation

```
Primary Actor: The System.
Flow:
  The System validates all tokens in the system.
  The System notifies users if their tokens are expired.
```

![token-v](https://github.com/Blamer-io/docs/blob/master/diagrams/token-validation.svg)

### Reading new Notifications

```
Primary Actor: The System.
Flow:
  The User got a new notification in GitHub.
  The System forwards notification to the User.
```

![notifications](https://github.com/Blamer-io/docs/blob/master/diagrams/notifications-read.svg)