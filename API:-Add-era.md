# `PUT` calendar/era?campaign={0}&era={1}

## Parameters

* campaign= `{0}` a valid campaign id

## Payload
~~~~
{
    'new_era': <newly defined era>,
    'previous_era': <era immediately preceeding the new era>
}
~~~~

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

#### Era invalid

Status: `400`

Message: `Invalid era`

#### Era exists

Status: `400`

Message: `Era already exists`