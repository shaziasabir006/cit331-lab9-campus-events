# Lab 9 notes

## Task 1: arrays
1. `unset()` removes an element but leaves the remaining numeric keys unchanged; it does not re-index them.
2. `array_filter()` preserves original keys, so matching records retained keys 2, 3, 4. Use `array_values()` to create a fresh zero-based list.
3. PHP equivalents are `array_map()`, `array_filter()` and `array_reduce()`.
4. `usort()` takes a comparison callback as its second argument. The spaceship operator `<=>` returns a negative, zero or positive integer according to the comparison.
5. An array of associative records has named fields for each record, which maps naturally to JSON objects inside a JSON array.

## Task 2: storage
1. `LOCK_EX` obtains an exclusive lock while writing so two requests do not write the data file simultaneously and overwrite/interleave each other's changes.
2. `loadEvents()` returns an empty array for a damaged JSON file. Catching the error avoids exposing a raw PHP exception and keeps the page from crashing.
3. `.htaccess` denies direct browser access to the JSON file, which contains application data. PHP can still read it from disk.
4. Expected storage test: Events before 6; Next id 7; Saved with a temporary event yes; Events during 7; findEvent found it yes; Restored original list yes; Events after 6.
5. Without a lock, concurrent writes could collide and one visitor's update could overwrite or corrupt the other's data.

## Task 3: list
| Address | Events shown |
|---|---:|
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 3 |
| category=Talk&when=past | 0 |

1. `use (...)` imports those outside variables into the anonymous function's scope.
2. ISO dates in `YYYY-MM-DD` order sort chronologically as strings because year, month and day are ordered from largest unit to smallest and are zero-padded.
3. A whitelist maps known message keys to safe fixed text; printing raw `$_GET` could cause reflected XSS.
4. `array_filter()` counts upcoming events, `array_sum(array_column(...))` totals seats, and `array_count_values(array_column(...))` counts categories.

## Task 4: add
1. Post-Redirect-Get redirects after a successful POST to a GET page. Refresh repeats the GET rather than resubmitting and duplicating the form.
2. `filter_var()` with `FILTER_VALIDATE_INT` validates seats. For `ten` it returns `false`.
3. `DateTimeImmutable::createFromFormat("!Y-m-d", ...)` must produce a date and formatting it back must exactly match the input; then the date is checked not to be in the past.
4. Changing the category to `Hacking` produces: "Choose a category from the list."
5. Escape text when printing it into HTML, not when saving it. This preserves the original data and safely encodes it for the output context.

## Task 5: delete and export
| Address | Status | What the page shows |
|---|---:|---|
| events.php | 200 | Events list |
| delete.php (typed in address bar) | 405 | Method not allowed; use POST |
| nonexistent.php | 404 | Not Found |
| data/events.json | 403 | Forbidden by .htaccess |
| export.php | 200 | CSV file download |

1. Delete must use POST because it changes server data; a GET link could be triggered accidentally by crawlers, previews or browser navigation.
2. `Content-Type` tells the browser the response is CSV; `Content-Disposition` tells it to download the response as a named attachment.
3. `basename()` strips directory components so a stored filename cannot use path traversal to target files outside uploads.
4. `fputcsv()` quotes/escapes fields as needed, so commas inside a value do not create extra columns.

## Task 6: upload
| Test | Result |
|---|---|
| Normal PNG | Accepted if it is a real image under 1 MB; saved under a random name and shown as a thumbnail |
| File over 1 MB | Rejected with the size message |
| fake.jpg (really text) | Rejected because its detected MIME type is not an allowed image |
| shell.png (really PHP) | Rejected because it is not a real allowed image |

1. `finfo` examines the file contents; a filename extension and browser-provided MIME type can be faked.
2. A random name avoids collisions and prevents trusting a user-supplied filename.
3. The uploads `.htaccess` disables directory listing and blocks PHP-like scripts from being served/executed there.
4. `upload_max_filesize` limits an individual uploaded file and `post_max_size` limits the whole POST body. Both are set in `php.ini`; restart Apache after changing them.

## Task 7: attack table
| # | What I did | What happened | Code that stopped it |
|---:|---|---|---|
| 1 | Submitted a title containing `<img src=x onerror=alert(1)>` | It is displayed as text; no alert should run | `e()` uses `htmlspecialchars()` on output |
| 2 | Opened `events.php?q=<script>alert(1)</script>` | Search box displays escaped text | `e($q)` escapes the query |
| 3 | Opened `delete.php` directly in the address bar | HTTP 405; data unchanged | POST-only method check and `Allow: POST` |
| 4 | Submitted delete with `id=abc` | Redirects to not-found message; data unchanged | `FILTER_VALIDATE_INT` and `findEvent()` |
| 5 | Uploaded a 2 MB image | Rejected; nothing saved | 1,000,000-byte size validation |
| 6 | Uploaded text renamed to `.png` | Rejected as not a real image | `finfo(FILEINFO_MIME_TYPE)` and `getimagesize()` |
| 7 | Opened `data/events.json` and `uploads/` in browser | Data is forbidden; uploads listing disabled | `Require all denied` and `Options -Indexes` |
| 8 | Opened `api/events.php?id=1%20OR%201=1` | HTTP 404 JSON error | Integer validation before looking up ID |

Something I would still improve: add CSRF tokens to POST forms, require login for admin pages, and move from JSON-file storage to a database with appropriate access controls.

## Submission reminders
- Publish a public GitHub repository named `cit331-lab9-campus-events`.
- Create and merge the seven task branches as described in the lab.
- Make at least 15 meaningful commits and push `main`.
- Capture the five required screenshots after running and testing locally.

## Project Structure

- `includes/` — Shared PHP functions and templates.
- `css/` — Application styles.
- `data/` — JSON event storage.
- `uploads/` — Uploaded event posters.
- `api/` — JSON API endpoint.

## Main Features

- PHP indexed and associative arrays.
- Event management using JSON files.
- Event search and category filters.
- Add and delete events with validation.
- CSV export and poster uploads.
- JavaScript fetch with a PHP JSON API.

## Technologies

PHP, HTML, CSS, JavaScript, JSON, Git and GitHub.
