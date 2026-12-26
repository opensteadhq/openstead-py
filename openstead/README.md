# Openstead Python SDK

Use the project URL and publishable key from **Connect** in Openstead Studio.
The client provides Data API, Auth, Storage, Realtime, and Functions through
the compatible protocol client.

```python
import os

from openstead import create_client

client = create_client(
    os.environ["OPENSTEAD_URL"],
    os.environ["OPENSTEAD_PUBLISHABLE_KEY"],
)
response = client.table("example").select("*").limit(1).execute()
```

Replace `example` with a table accessible under your project's row-level
security policies. Use `acreate_client` in async applications.
