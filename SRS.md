1. [Glossary](#glossary)
2. [Functional Requirements](#functional-requirements)
   1. [Registration](#registration)
   2. [Onboarding new Tokens](#onboarding-new-tokens)
3. [Non-Functional Requirements](#non-functional-requirements)
   1. [Maintainability](#maintainability)
   2. [Testability](#testability)
   3. [Traceability](#traceability)
   4. [Performance](#performance)
   5. [Scalability](#scalability)

## Glossary

* Token: A GitHub token, specifically an "access token" or "personal access token," is a security credential that grants a 
  user or application permission to access and interact with resources on the GitHub platform.

## Functional Requirements

### Registration

```text
The User registers in the System, the System may accept tokens
from that user.
```

### Onboarding new Tokens

```text
The User provides a token, the System starts to deliver
notifications by that token.
```

## Non-Functional Requirements

### Maintainability

```text
The system should be designed with strong maintainability in mind,
the maximum time required to fix a bug must be less than 2 hours.
```

### Testability

```text
The system code coverage must be at least 80%.
```

### Traceability

```text
The system should generate logs for search queries, errors,
and other relevant events to facilitate troubleshooting and analysis.
```

### Performance

```text
Being installed on a test server the system must respond in less than 200ms
on any request from Registration and Adding new Tokens.
```

### Scalability

```text
The system should be designed to scale horizontally,
allowing for the addition of more search engine instances to handle
traffic spikes.
```
