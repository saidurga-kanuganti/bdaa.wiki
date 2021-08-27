
import seaborn as se
import pandas as pd

path='/Data.csv'
df=pd.read_csv(path)

df.head(10)

df.shape

df.dtypes