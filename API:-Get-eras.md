# `GET` calendar/era?campaign={0}

## Parameters

* campaign= `{0}` a valid campaign id

## Response

### Success

Status: `200`

Payload:
~~~~
{
    'eras': [
        <ordered list of eras: last element is most recent>
    ]
}
~~~~

### Error

#### Campaign id invalid

Status: `400`

Message: `Invalid campaign`