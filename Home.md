Welcome to the aita wiki!

# Usage

### Extracting Data from r/amitheasshole

- Python version 3.6.8

```sh
python extractor.py --min_count <min_count> --start_epoch <start_epoch>
```

input|description|default_value
--- | --- | ---
min_count| Data will be fetched in batches until all classes have a <min_count> number of posts associated with it (OPTIONAL)| 100
start_epoch| Posts will be fetched started from that epoch (OPTIONAL)| 1546300800 (2019/01/01)
