# `POST` auth/register

## Payload

~~~~
{
    'username': <username field>,
    'password': <MD5 hash of password field>,
    'email': <email field>
}
~~~~

## Response

### Success

Status: `200`

Payload:
~~~~
{
    @TODO:
}
~~~~

### Error

#### Username exists

Status: `400`

Message: `Username already exists`

#### Email invalid

Status: `400`

Message: `Invalid email`