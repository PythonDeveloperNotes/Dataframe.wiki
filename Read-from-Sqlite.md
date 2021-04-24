```python
import pandas as pd
import sqlite3
conn = sqlite3.connect("flights.db")
df = pd.read_sql_query("select * from airlines limit 5;", conn)
df
```

## References:
1. https://www.dataquest.io/blog/python-pandas-databases/