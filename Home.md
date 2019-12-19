Welcome to the emulator-manager-api wiki!

- Alter Table

```
ALTER TABLE threads ALTER COLUMN metadata SET DATA TYPE jsonb   USING metadata::jsonb;;
```

- List models

```
select jsonb_object_keys(metadata->'thread'->'models') from threads;
```

- List 
- Filter by models

```
select t.threadid from threads t LEFT JOIN LATERAL (SELECT ARRAY(SELECT * FROM jsonb_object_keys(t.metadata->'thread'->'models')) AS keys) k ON true WHERE 'https://w3id.org/okn/i/mint/cycles-0.9.4-alpha-simple-texas'=ANY(k.keys);
```

-  
