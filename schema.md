# Database Schema

## `pokemon`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key       |
| `name`                | string        | not null, indexed, unique   |
| `attack`                   | integer        | not null   |
| `defense`                   | integer        | not null   |
| `poke_type`                   | string        | not null   |
| `moves`                   | string[]        | not null   |
| `created_at` .            | datetime      | not null                    |
| `updated_at` .            | datetime      | not null                    |

* index on `name, unique: true`