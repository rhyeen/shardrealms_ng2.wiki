# `GET` calendar/now?campaign={0}

## Parameters

* campaign= `{0}` a valid campaign id

## Response

### Success

#### Date already set

Status: `200`

Payload:
~~~~
{
    'era': <the current era>,
    'year': <the current year>,
    'month': <the current month>,
    'week': <the current week of the month>,
    'day': <the current day of the week>
}
~~~~

#### Date never set

Status: `200`

Payload:
~~~~
{
    'era': 'Redawn',
    'year': '1744',
    'month': 'Harvesson',
    'week': 'Coming',
    'day': 1
}
~~~~

### Error

#### Campaign id invalid

Status: `400`

Message: `Invalid campaign`