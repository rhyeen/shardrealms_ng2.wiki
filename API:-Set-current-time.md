# `POST` calendar/now?campaign={0}

## Parameters

* campaign= `{0}` a valid campaign id

## Payload

~~~~
{
    'era': <the new era>,
    'year': <the new year>,
    'month': <the new month>,
    'week': <the new week of the month>,
    'day': <the new day of the week>
}
~~~~

## Response

### Success

Status: `200`

Message: `Success`

### Error

#### Campaign id invalid

Status: `400`

Message: `Invalid campaign`

#### Era doesn't exist

Status: `400`

Message: `Era does not exist`

#### Invalid fields

Status: `400`

Payload:
~~~~
{
    'era': <'BAD' if invalid, undefined otherwise>,
    'year': <'BAD' if invalid, undefined otherwise>,
    'month': <'BAD' if invalid, undefined otherwise>,
    'week': <'BAD' if invalid, undefined otherwise>,
    'day': <'BAD' if invalid, undefined otherwise>
}
~~~~