## Step 2: Claude's trace of the update method

### Walkthrough of `update` and root cause

Found it — found `../learn-ops-api/LearningAPI/views/student_view.py`. Here's the walkthrough of the `update` method (lines 77-100):

#### Step by step

1. **Look up the student**: `student = NssUser.objects.get(pk=pk)` — fetches the `NssUser` row by primary key.
2. **Authorization check**: confirms the requesting user is either the student themselves or a staff member. If not, returns `401` and stops.
3. **Conditionally set fields**:
   ```python
   if "slack_handle" in request.data:
       student.slack_handle = request.data["slack_handle"]
   if "gitub_handle" in request.data:
       student.gitub_handle = request.data["gitub_handle"]
   ```
4. **Return `204 No Content`** immediately after.

#### The bug

**`student.save()` is never called.** The method sets `student.slack_handle` on the in-memory Python object, but that assignment only changes the object living in the request's memory — it does not touch the database. Since Django ORM requires an explicit `.save()` (or `.update()`) call to persist changes, and there's none between line 88 and the `return` on line 92, the change is silently dropped as soon as the request/response cycle ends.

That's exactly consistent with the symptom: the API returns `204` (success) because nothing raised an exception, but on the next page load the fetched data reflects the still-unchanged database row.

##### Secondary bug worth noting
Line 89-90 checks `request.data["gitub_handle"]` (typo — missing "h") and assigns it to `student.gitub_handle` (same typo). If the actual model field is `github_handle`, this branch would also silently fail — either via `AttributeError` (caught by the broad `except Exception` at line 99, returning a 500) or, if `gitub_handle` happens to exist as some other stray attribute, it would just set a bogus attribute that's never saved either. Worth checking the `NssUser` model to see if `gitub_handle` is a real field or a typo for `github_handle`.

#### The fix

Add `student.save()` after setting the fields, e.g.:

```python
if "slack_handle" in request.data:
    student.slack_handle = request.data["slack_handle"]
if "gitub_handle" in request.data:
    student.gitub_handle = request.data["gitub_handle"]

student.save()
```

### Why the change doesn't reach the database without `save()`

That gap is explained by how Django's ORM models represent database rows — it doesn't use a "unit of work" pattern that tracks changes automatically.

#### The concept

When you call `NssUser.objects.get(pk=pk)`, Django runs a `SELECT` and builds a plain Python object in memory, populating its attributes from the row. From that point on, **that object is disconnected from the database.** It's not a live proxy, and it's not being watched for changes.

When you write `student.slack_handle = request.data["slack_handle"]`, you're doing ordinary Python attribute assignment — the same as setting an attribute on any object. Django has no mechanism observing that line. Nothing marks the object as "dirty," nothing queues an update, nothing happens at the database level.

The **only** way to turn that in-memory mutation into a SQL statement is to explicitly call `student.save()` (which issues an `UPDATE ... WHERE id = pk`), or use a queryset-level `NssUser.objects.filter(pk=pk).update(slack_handle=...)`, which writes directly without ever materializing a Python object.

#### Why this trips people up

Some other ORMs (e.g., SQLAlchemy's default "Session" pattern, or Hibernate in Java) implement an actual **unit-of-work / identity map**: the ORM tracks every attribute you touch on a loaded object and automatically flushes an `UPDATE` for you at the end of a transaction or session, even if you never call something like `.save()`. Django deliberately does **not** work that way — its philosophy is "explicit is better than implicit," so persistence is always a deliberate, visible call.

So the mental model to hold onto: **a Django model instance is a snapshot, not a live binding.** Mutating it only changes memory; you must explicitly tell Django to write that snapshot back with `.save()`.

That's exactly why `update()` in `student_view.py` "succeeds" (no exception, `204` returned) while the database row never changes — the code mutates the snapshot and then discards it.

## Step 7: Test passing output

Command: `docker compose exec api pytest LearningAPI/tests/test_student_update.py -v`

```
============================= test session starts ==============================
platform linux -- Python 3.11.11, pytest-9.0.3, pluggy-1.6.0 -- /usr/local/bin/python3
cachedir: .pytest_cache
django: version: 5.2.13, settings: LearningPlatform.test_settings (from ini)
rootdir: /app
configfile: pytest.ini
plugins: django-4.12.0, cov-7.1.0
collecting ... collected 1 item

LearningAPI/tests/test_student_update.py::StudentPartialUpdateTests::test_patch_slack_handle_persists_to_database PASSED [100%]

============================== 1 passed in 1.28s ===============================
```
