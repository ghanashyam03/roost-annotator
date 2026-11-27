# Roost Box Annotator

A small web page for checking and drawing bat boxes on thermal images together.
Open the site, type your name, a 4-digit PIN and the team code you were given.

The page talks to a Supabase database; the key in `index.html` is the public "publishable" key,
and all access is controlled by row-level security in the database.
