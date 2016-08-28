# `DELETE` calendar/era?campaign={0}&era={1}

## Parameters

* campaign= `{0}` a valid campaign id
* era= `{1}` an existing era

## Response

### Success

Status: `200`

Message: `Success`

### Error

#### Campaign id invalid

Status: `400`

Message: `Invalid campaign`

#### Era invalid

Status: `400`

Message: `Invalid era`