# `POST` calendar/era?campaign={0}

## Parameters

* campaign= `{0}` a valid campaign id

## Payload
~~~~
{
    'new_era': <new name of era. Same as 'old_era' if not altered>,
    'old_era': <previous name of the era>
    'previous_era': <era immediately preceeding the era being updated>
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

#### Invalid fields

Status: `400`

Payload:
~~~~
{
    'new_era': <'BAD' if invalid, undefined otherwise>,
    'old_era': <'BAD' if invalid, undefined otherwise>,
    'previous_era': <'BAD' if invalid, undefined otherwise>
}
~~~~

#### Era exists

Status: `400`

Message: `New era name already exists`