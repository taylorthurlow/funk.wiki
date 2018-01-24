Currently, processing big data requires using libraries which rely on programming languages which are not built or designed to handle large amounts of data in an efficient way. Because functional languages are more adept at parallel processing, a purpose-built functional language is a solution to processing these large batches of data.

An example dataset would be average temperature over several years:

```
1979   23   23   2   43   24   25   26   26   26   26   25   26
1980   26   27   28  28   28   30   31   31   31   30   30   30 
1981   31   32   32  32   33   34   35   36   36   34   34   34 
1984   39   38   39  39   39   41   42   43   40   39   38   38
1985   38   39   39  39   39   41   41   41   00   40   39   39
```

From this dataset, you can get an idea upon looking that the data is monthly data for each year collected. However, in most programming languages, this data must be split and processed separately counting each row and column. This requires assumptions to be made about the data being collected and does not allow for changes in processing in the way the data is processed. 

If we look at similar data but now with no context. It becomes harder and a classic program would still try to process the data but give us the wrong results. 

```
73.0	66.0	45.0	74.0	66.0	58.0	
73.0	66.0	45.0	74.0	66.0	57.0	
74.0	66.0	45.0	74.0	66.0	57.0	
74.0	66.0	45.0	75.0	66.0	58.0	
74.0	66.0	45.0	75.0	66.0	58.0	
75.0	65.0	53.0	78.0	65.0	58.0	
75.0	65.0	53.0	78.0	65.0	58.0	
75.0	65.0	53.0	79.0	65.0	58.0	
75.0	65.0	52.0	79.0	65.0	58.0	
75.0	65.0	52.0	79.0	65.0	58.0	
75.0	65.0	53.0	79.0	65.0	58.0	
75.0	65.0	53.0	79.0	65.0	58.0	
75.0	65.0	53.0	79.0	65.0	58.0	
74.0	63.0	55.0	81.0	63.0	57.0	
74.0	63.0	55.0	81.0	63.0	57.0	
74.0	63.0	55.0	81.0	63.0	57.0	
74.0	64.0	54.0	80.0	64.0	57.0	
74.0	63.0	55.0	82.0	63.0	57.0	
74.0	63.0	55.0	82.0	63.0	57.0	
74.0	63.0	55.0	82.0	63.0	57.0	
74.0	63.0	55.0	82.0	63.0	57.0	
74.0	63.0	55.0	82.0	63.0	57.0	
74.0	63.0	55.0	82.0	63.0	57.0	
74.0	63.0	55.0	82.0	63.0	57.0	
73.0	62.0	55.0	81.0	62.0	56.0	
73.0	62.0	55.0	81.0	62.0	56.0	
73.0	62.0	55.0	81.0	62.0	56.0	
73.0	62.0	55.0	81.0	62.0	56.0	
73.0	62.0	55.0	81.0	62.0	57.0	
74.0	63.0	54.0	81.0	63.0	57.0	
74.0	63.0	54.0	81.0	63.0	57.0	
74.0	63.0	54.0	80.0	63.0	57.0	
74.0	63.0	54.0	80.0	63.0	57.0	
```

From this data it now not clear what is being processed. But storing this data in a language designed for data processing, we can now search, find anomalies and make sense for what is happening.