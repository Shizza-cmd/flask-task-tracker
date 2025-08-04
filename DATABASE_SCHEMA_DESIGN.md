# Users Table
id                  (Primary Key)
email               (Unique)
username            (Unique)
password_hash
oauth_provider      (Google, GitHub, etc.)
oauth_id
created_at
updated_at

Categories Table:
id                  (Primary Key)
user_id             (Foreign Key)
name
description
color               (for UI)
created_at
updated_at

Tasks Table:
id                  (Primary Key)
user_id             (Foreign Key)
category_id         (Foreign Key)
title
description
status              (pending, in_progress, completed)
priority            (low, medium, high)
due_date
created_at
updated_at