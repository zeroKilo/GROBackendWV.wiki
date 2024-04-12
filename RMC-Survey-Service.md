Custom RMC service for surveys.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetSurveys](#1-GetSurveys) |

# (1) GetSurveys

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Survey](#GR5_Survey)> | _outSurveys |

# Types

## GR5_Survey

| Type | Name |
|------|------|
| Uint32 | mId |
| Uint8 | mWeight |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | mSurveyTrigger |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | mSurveyURL |