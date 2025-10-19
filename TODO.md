# Migration to SQLAlchemy - TODO List

## Step 1: Remove Raw SQLite Code
- [ ] Remove sqlite3 import
- [ ] Remove create_connection() function
- [ ] Remove create_tables() function
- [ ] Remove create_test_data() function
- [ ] Remove create_indexes() function

## Step 2: Update Imports
- [x] Ensure proper imports for SQLAlchemy models

## Step 3: Migrate CRUD Operations
- [x] Update add_student() route to use SQLAlchemy
- [x] Update view() route to use SQLAlchemy
- [x] Update view_student() route to use SQLAlchemy
- [x] Update edit_student() route to use SQLAlchemy
- [x] Update delete_student() route to use SQLAlchemy

## Step 4: Migrate Search and API Routes
- [ ] Update search_students() route to use SQLAlchemy
- [ ] Update api_search_students() route to use SQLAlchemy
- [ ] Update api_advanced_search() route to use SQLAlchemy
- [ ] Update api_export_search() route to use SQLAlchemy
- [ ] Update api_bulk_actions() route to use SQLAlchemy
- [ ] Update api_recent_students() route to use SQLAlchemy
- [ ] Update api_check_duplicate() route to use SQLAlchemy

## Step 5: Update Dashboard and Other Routes
- [ ] Update dashboard() route to use SQLAlchemy

## Step 6: Update Main Block
- [x] Replace create_tables(), create_indexes(), create_test_data() with SQLAlchemy equivalents
- [x] Use db.create_all() and seed data with SQLAlchemy

## Step 7: Testing
- [ ] Test all routes and functionality
- [ ] Verify database operations work correctly
