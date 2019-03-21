# Database Schema

## Users
* id, integer, not_null, primary_key
* username, string, not_null, unique
* password_digest, string, not_null
* session_token, string, not_null, indexed, unique
* created_at, datetime, not_null
* updated_at, datetime, not_null
    
* index on username, unique: true
* index on session_token, unique: true

## Runs
* id, integer, not_null, primary_key
* name, string, not_null
* user_id, integer, not_null,foreign_key
* created_at, datetime, not_null
* updated_at, datetime, not_null

## Comments
* id, integer, not_null, primary_key
* body, text, not_null
* user_id, integer, not_null, foreign_key
* run_id, integer, not_null, foreign_key
* created_at, datetime, not_null
* updated_at, datetime, not_null

## Friends
* id, integer, not_null, primary_key
* user_id, integer, not_null, foreign_key
* friend_id, integer, not_null, foreign_key
* created_at, datetime, not_null
* updated_at, datetime, not_null

## Maps
* id, integer, not_null, primary_key
* run_id, integer, not_null, foreign_key
* ...
* created_at, datetime, not_null
* updated_at, datetime, not_null

* index on run_id, unique: true