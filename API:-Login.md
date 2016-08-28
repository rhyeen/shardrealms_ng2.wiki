# `POST` v1/auth/login

## Payload

~~~~
{
    'username': <valid username>,
    'password': <matching password MD5 hash>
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

#### Invalid Credentials

Status: `401`

Message: `Failed to authenticate`

#### Username doesn't exist

Status: `401`

Message: `Username does not exist`