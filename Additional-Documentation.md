## Get the list of scrips

```python

from nsepy.symbols import *
scrip_list = get_symbol_list()
scrip_list.columns = ['SYMBOL', 'NAME OF COMPANY', 'SERIES', 'DATE OF LISTING','PAID UP VALUE', 'MARKET LOT', 'ISIN NUMBER', 'FACE VALUE'] # To remove the 'space' before the name of the columns.

```

## Get the list of scrips