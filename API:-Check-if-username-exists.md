# `GET` auth/check?username={0}

## Parameters

* username= `{0}` a username to check against

## Response

### Success

#### Username doesn't exist

Status: `200`

Message: `Username does not exist`

#### Username exists

Status: `200`

Message: `Username already exists`

### Error

#### Username invalid

Status: `400`

Message: `Invalid username`