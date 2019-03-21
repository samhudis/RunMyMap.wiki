# Database Schema

## Users
* id
* username
* password_digest
* session_token
* created_at
* updated_at
    
* index on username, unique: true
* index on session_token, unique: true

## Runs
* id
* name
* user_id
* created_at
* updated_at

## Comments
* id
* body
* user_id
* run_id
* created_at
* updated_at

## Friends
* id
* user_id
* friend_id
* created_at
* updated_at

## Maps
* id
* run_id
* ...
* created_at
* updated_at

* index on run_id, unique: true