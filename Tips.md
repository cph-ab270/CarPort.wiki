# If the tests don't pass:
1. there are some tables in your test database, that are not mapped in the form of entity beams, if this is the case, simply delete all tables from your testing database. Read the log, if it throws SQLExceptions it's probably this
2. There is a logical error in tests, so they don't pass for real