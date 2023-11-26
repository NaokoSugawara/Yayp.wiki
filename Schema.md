### users

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| id              | bigint        | not null, primary key     |
| first_name      | string        | not null, indexed, unique |
| last_name       | string        | not null, indexed, unique |
| email           | string        | not null, indexed, unique |
| zipcode         | string        | not null                  |
| password_digest | string        | not null                  |
| session_token   | string        | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many :reviews
* has_many :business

### reviews

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| id              |     bigint    | not null, primary key          |
| body            |     string    | not null                       |
| author_id       |    integer    | not null, indexed, foreign key |
| business_id     |    integer    | not null, indexed, foreign key |
| created_at      |    datetime   | not null                       |
| updated_at      |    datetime   | not null                       |
| updated_at      |    datetime   | not null                       |

* author_id references users
* index on author_id
* belongs_to :author
* belongs_to :business

### businesses

| **column name** | **data type** | **details**           |
|-----------------|:-------------:|-----------------------|
| id              |     bigint    | not null, primary key |
| name            |     string    | not null              |
| address         |     string    | not null              |
| city            |     string    | not null              |
| state           |     string    | not null              |
| zipcode         |     string    | not null              |
| website         |     string    | not null              |
| tel             |     string    | not null              |
| stars           |    integer    | not null              |
| review_count    |    integer    | not null              |
| hours           |     string    |                       |
| owner_id        |     bigint    | not null              |

* owner_id references users
* index on owner_id, business_id
* has_many reviews
* belongs_to :owner