#### Add names for branch and sector ids in dataframe
```
exp = pd.read_csv('path to InstrumentExp.csv',delimiter=',')  
df = guldgruvan.instruments()  
df_comp = pd.merge(df,exp)  
```