While running, the script will also print out your query, and the number of hits for each matching taxonomic level to the screen. 

### ! Output log differences between python and shell versions !
- In the python version, duplicated query/queries, if present, will be marked as "Duplicate query:"
- In the shell version, duplicated query/queries will be counted as usual and not be marked as "Duplicate query". However, the output file will still be deduplicated.

<br>Python screen output:
```
=== Searching user query #1 ===
Query:Histioteuthis celetaria celetaria	Level:subspecies	# Hits:0
Query:Histioteuthis celetaria	Level:species	# Hits:0
Query:Histioteuthis	Level:genus	# Hits:1
=== Searching user query #2 ===
Query:Histioteuthis corona corona	Level:subspecies	# Hits:0
Query:Histioteuthis corona	Level:species	# Hits:0
Duplicate query: Genus Histioteuthis has already been processed.
=== Searching user query #3 ===
Query:Stomias boa boa	Level:subspecies	# Hits:0
Query:Stomias boa	Level:species	# Hits:2
Query:Stomias	Level:genus	# Hits:11
=== Searching user query #4 ===
Query:Lampadena urophaos atlantica	Level:subspecies	# Hits:0
Query:Lampadena urophaos	Level:species	# Hits:3
Query:Lampadena	Level:genus	# Hits:5
 ```
<br>Shell screen output:
```
=== Searching query #1====
Query:Histioteuthis celetaria celetaria Level:subspecies        # Hits: 0
Query:Histioteuthis celetaria   Level:species   # Hits: 0
Query:Histioteuthis     Level:genus     # Hits: 1
=== Searching query #2====
Query:Histioteuthis corona corona       Level:subspecies        # Hits: 0
Query:Histioteuthis corona      Level:species   # Hits: 0
Query:Histioteuthis     Level:genus     # Hits: 1
=== Searching query #3====
Query:Stomias boa boa   Level:subspecies        # Hits: 0
Query:Stomias boa       Level:species   # Hits: 2
Query:Stomias   Level:genus     # Hits: 11
=== Searching query #4====
Query:Lampadena urophaos atlantica      Level:subspecies        # Hits: 0
Query:Lampadena urophaos        Level:species   # Hits: 3
Query:Lampadena Level:genus     # Hits: 5
```