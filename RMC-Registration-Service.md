Custom RMC service for new account registration.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [CreateRecruit](#1-CreateRecruit) |
| 2 | [MigrateRecruitToUbiAccount](#2-MigrateRecruitToUbiAccount) |

# (1) CreateRecruit

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| Uint32 | _RecruitID |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | _RecruitName |

# (2) MigrateRecruitToUbiAccount

## Request

| Type | Name |
|------|------|
| Uint32 | _RecruitID |
| Uint32 | _UbiID |

## Response

Empty response.