#### DELETE
```basic
DELETE "filename"
```

Deletes the specified file from the filesystem.  

If the file does not exist or cannot be removed (e.g., due to it being open), an error will be raised.

Example:
```basic
DELETE "old_config.txt"
```
